---
layout: post
title: "A CI Pipeline with GitHub Actions"
subtitle: "Every push builds VideoStore, creates a fresh database in a SQL Server container, starts the API and tests film CRUD over HTTP."
description: "Setting up GitHub Actions for VideoStore: building the solution, publishing the database project into a SQL Server service container, running the API, and a smoke test that exercises film CRUD end to end."
date: 2026-12-04
category: Tooling
---

{% raw %}

*A how-to from the [VideoStore series](/videostore/). It builds on [SQL Server in Docker with a Database Project](/sql-server-docker-database-project/).*

## What CI is, and why now

**Continuous integration (CI)** means every change pushed to GitHub is automatically built and tested on a clean machine. If something breaks, I find out within minutes of the push that broke it, not weeks later.

Dave Farley's advice is to set up the pipeline *first* and let it grow with the project. VideoStore was ready for it as soon as the database became a database project: the pipeline can now do on a fresh Linux machine exactly what I do on my PC.

There are no unit tests yet, so this first version proves the whole system works together:

```
push to GitHub
   → build the solution (API, library, database project)
   → start a throwaway SQL Server 2022
   → publish the database: tables, stored procedures, test data
   → start the API
   → smoke test: film CRUD over real HTTP
   → green tick, or red cross and logs
```

## The files

```
.github/
  workflows/
    ci.yml               the pipeline
  scripts/
    smoke-test.sh        the CRUD checks
.gitattributes           keeps the script's line endings Linux-friendly
```

GitHub runs any workflow file it finds in `.github/workflows/`.

## One-time setup: the password secret

The pipeline's SQL Server needs an `sa` password, and passwords don't belong in the repo, even for a throwaway database. GitHub stores them as **secrets**:

1. On GitHub, open the repo → **Settings → Secrets and variables → Actions**.
2. **New repository secret**, name `SQL_SA_PASSWORD`.
3. Value: a strong password (8+ characters, upper and lower case, a number and a symbol). It doesn't need to match my local one.

In the workflow it's read as `${{ secrets.SQL_SA_PASSWORD }}`, and GitHub hides it in the logs as `***`.

The first step of the job checks the secret is actually there, so a missing secret fails immediately with a clear message instead of a minute of confusing login errors:

```yaml
- name: Check the SQL password secret is set
  run: |
    if [ -z "$SA_PASSWORD" ]; then
      echo "::error::The SQL_SA_PASSWORD secret is missing or empty."
      exit 1
    fi
```

`::error::` makes GitHub show the message as a red annotation on the run's summary page.

## One-time setup: pin the .NET SDK

GitHub's Linux machines come with several .NET SDKs installed, and .NET always picks the newest. My PC builds with SDK 10; CI was quietly building with SDK 11. A `global.json` in the repo root makes every machine use the same one:

```
dotnet new globaljson --sdk-version 10.0.301 --roll-forward latestFeature
```

```json
{
  "sdk": {
    "version": "10.0.301",
    "rollForward": "latestFeature"
  }
}
```

`latestFeature` allows any newer .NET 10 SDK (which is what `setup-dotnet` installs) but never 11.

## The workflow, step by step

### When it runs

```yaml
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
```

On every push to `main`, on every pull request, and on demand: `workflow_dispatch` adds a **Run workflow** button on the Actions tab.

### The machine and the database

```yaml
jobs:
  build-and-test:
    runs-on: ubuntu-latest

    env:
      SA_PASSWORD: ${{ secrets.SQL_SA_PASSWORD }}

    services:
      sqlserver:
        image: mcr.microsoft.com/mssql/server:2022-latest
        env:
          ACCEPT_EULA: "Y"
          MSSQL_SA_PASSWORD: ${{ secrets.SQL_SA_PASSWORD }}
        ports:
          - 1433:1433
```

- `runs-on: ubuntu-latest` gives a fresh Linux virtual machine for every run. Nothing carries over from the last one.
- `services` starts a **service container** alongside the job: the same SQL Server 2022 image as my local Docker container, removed when the job ends. That's why the database project targets SQL Server 2022 (`Sql160`): local and CI must match.
- There's no LocalDB here. LocalDB is Windows-only, which is the whole reason the project moved to Docker.

### Build

```yaml
- uses: actions/checkout@v4

- uses: actions/setup-dotnet@v4
  with:
    dotnet-version: '10.0.x'

- name: Build everything (API, library, database project)
  run: dotnet build -c Release
```

`dotnet build` at the root builds the whole solution, including the SDK-style database project, which produces `VideoStore.Database/bin/Release/VideoStore.Database.dacpac`. A SQL error in a table or stored procedure file fails the pipeline right here.

### SqlPackage

```yaml
- name: Install SqlPackage
  run: |
    dotnet tool install -g microsoft.sqlpackage
    echo "$HOME/.dotnet/tools" >> "$GITHUB_PATH"
```

The same tool used locally. The second line adds .NET's tools folder to the `PATH` for the following steps: the CI version of "close and reopen cmd".

### Wait for SQL Server

```yaml
- name: Wait for SQL Server to be ready
  run: |
    for i in $(seq 1 30); do
      for tools in /opt/mssql-tools18/bin /opt/mssql-tools/bin; do
        if docker exec "${{ job.services.sqlserver.id }}" "$tools/sqlcmd" \
             -S localhost -U sa -P "$SA_PASSWORD" -C -Q "SELECT 1" > /dev/null 2>&1; then
          echo "SQL Server is ready"
          exit 0
        fi
      done
      echo "Waiting for SQL Server ($i)..."
      sleep 2
    done
    docker logs "${{ job.services.sqlserver.id }}"
    exit 1
```

SQL Server takes a few seconds to start, just like it did locally ("ready for client connections" in `docker logs`). This step keeps asking it to run `SELECT 1`, using the `sqlcmd` tool that's already inside the container, until it answers, for up to a minute. If it never does, it prints the container's log and fails.

### Publish the database

```yaml
- name: Publish the database (tables, stored procedures, test data)
  run: |
    sqlpackage /Action:Publish \
      /SourceFile:"VideoStore.Database/bin/Release/VideoStore.Database.dacpac" \
      /TargetConnectionString:"Server=localhost,1433;Database=Videostore;User Id=sa;Password=$SA_PASSWORD;TrustServerCertificate=True"
```

The same command as on my PC, with Linux-style forward slashes. The post-deployment script runs too, so the database starts with the known test data: Jaws and Aliens with copies, Ghostbusters without.

### Start the API

```yaml
- name: Start the API
  env:
    ASPNETCORE_URLS: http://localhost:5000
    ConnectionStrings__SqlDb: Server=localhost,1433;Database=Videostore;User Id=sa;Password=${{ secrets.SQL_SA_PASSWORD }};TrustServerCertificate=True
  run: |
    nohup dotnet run --project VideoStore.Api -c Release --no-build --no-launch-profile > api.log 2>&1 &
    for i in $(seq 1 30); do
      if curl -s -o /dev/null http://localhost:5000/api/films; then
        echo "API is up"
        exit 0
      fi
      sleep 2
    done
    cat api.log
    exit 1
```

This is where the earlier design decisions pay off:

- **`ConnectionStrings__SqlDb`** is an environment variable that overrides `ConnectionStrings:SqlDb` in `appsettings.json` (the double underscore stands for the colon). The code still asks for `"SqlDb"` and never knows it's in CI. Locally, user secrets play the same role.
- **`ASPNETCORE_URLS`** tells the API to listen on plain HTTP port 5000. There's no development certificate on the CI machine.
- **`--no-launch-profile`** stops `dotnet run` using `launchSettings.json`, which would otherwise set its own ports and environment from my PC.
- **`nohup ... &`** starts the API in the background so the pipeline can carry on, with its output saved to `api.log`.
- The loop waits until the API answers before testing it.

### Test, and show the logs on failure

```yaml
- name: Smoke test film CRUD
  run: bash .github/scripts/smoke-test.sh http://localhost:5000

- name: Show the API log if anything failed
  if: failure()
  run: cat api.log || true
```

`if: failure()` only runs when an earlier step has failed, so the API's own error messages end up in the pipeline log.

## The smoke test

A **smoke test** is a quick check that the main paths work at all, not a thorough test suite. `smoke-test.sh` uses `curl` to send real HTTP requests and `jq` to read the JSON responses (both are already on GitHub's Linux machines), and checks every status code the film endpoints can return:

| Request | Expect |
|---|---|
| GET all films | 200, list not empty |
| POST a new film | 201, keeps the new Id |
| GET it by Id | 200 |
| PUT an update | 200, and the title changed |
| PUT with mismatched Ids | 400 |
| DELETE it | 204 |
| GET it again | 404 |
| DELETE it again | 404 |
| DELETE Jaws, which has copies | 409 |

The core of it is two small functions:

```bash
# request METHOD URL [JSON]  -> sets STATUS; the body goes in $BODY_FILE
request() {
  local method=$1 url=$2 data=${3:-}
  if [ -n "$data" ]; then
    STATUS=$(curl -s -o "$BODY_FILE" -w '%{http_code}' -X "$method" "$url" \
             -H 'Content-Type: application/json' -d "$data")
  else
    STATUS=$(curl -s -o "$BODY_FILE" -w '%{http_code}' -X "$method" "$url")
  fi
}

# check "description" EXPECTED
check() {
  if [ "$STATUS" = "$2" ]; then
    echo "PASS  $1 ($STATUS)"
  else
    echo "FAIL  $1: expected $2, got $STATUS"
    FAILED=1
  fi
}
```

and each test reads like the table above:

```bash
request POST "$BASE" "$(film_json 0 'CI Smoke Test Film')"
check "POST a new film" 201
NEW_ID=$(jq -r '.id' "$BODY_FILE")

request DELETE "$BASE/$NEW_ID"
check "DELETE the new film" 204
```

Like the Postman collection I planned, it creates its own film rather than relying on Ids that happen to exist, so it works on any fresh database. If any check fails, the script exits with an error and the pipeline goes red.

The script was also checked the other way round before trusting it: against a deliberately broken stand-in API where delete returned 200, it reported `FAIL  DELETE the new film: expected 204, got 200` and failed. A test that can't fail proves nothing.

It also runs locally in Git Bash against the API on my PC:

```
bash .github/scripts/smoke-test.sh http://localhost:5154
```

## Things the pipeline has to handle

- **No LocalDB on Linux.** The database has to come from the database project, published into a container.
- **SQL Server isn't instantly ready.** Hence the wait loop before publishing.
- **The connection string must come from configuration,** never from code, so CI can override it with an environment variable.
- **`launchSettings.json` is for my PC,** so `--no-launch-profile`.
- **Windows line endings break bash.** A script saved on Windows gets `\r\n` line endings, and bash on Linux fails with `$'\r': command not found`. The `.gitattributes` line `*.sh text eol=lf` makes Git always store shell scripts with Linux endings.
- **Secrets, not passwords in files,** even for a throwaway database.

## What caught me out

It took ten runs to go green. Almost every failure was a difference between my PC and a clean Linux machine, which is exactly what CI is for.

**`git push` denied with a 403.** Windows had remembered a sign-in for a different GitHub account, which had no access to the repo. Putting the username in the remote address makes Git keep a separate sign-in for it:

```
git remote set-url origin https://ikmcn@github.com/ikmcn/VideoStore.git
```

**"The project file ... was not found."** The solution pointed at `VideoStore.Api/VideoStore.Api.csproj`, but the folder in the repo was named differently. **Windows ignores upper and lower case in file names; Linux doesn't.** On Linux, `Videostore.Api` and `VideoStore.Api` are two different folders, and an earlier typo (`Videstore.Api`) didn't help. The fix was renaming the folder and project so the solution, the folder, the `.csproj` and the workflow all match character for character. For a case-only rename on Windows, Git needs two steps:

```
git mv Videostore.Api temp-api
git mv temp-api VideoStore.Api
```

**A project nobody ran broke the build.** The old console test app still called the library's methods the pre-async way (`foreach` over a `Task`, `CreateFilm` with six arguments). I'd never noticed because I only ran the API. CI builds *everything* in the solution. The API and the smoke test had replaced it anyway, so it was removed (`dotnet sln remove`, then `git rm -r`).

**A different .NET SDK in CI.** The log paths showed `/usr/share/dotnet/sdk/11.0.100/`, while my PC uses SDK 10. The API then failed with OpenAPI source-generator errors (`The type or namespace name 'OpenApi' does not exist in the namespace 'Microsoft'`) that never happened locally. Pinning the SDK with `global.json` fixed it.

**"Re-run jobs" doesn't pick up new commits.** It rebuilds the same old commit, so a fix I'd just pushed looked like it hadn't worked. A new push starts its own run; **Run workflow** (from `workflow_dispatch`) builds whatever is on `main` now. Every run shows the commit message it built, which is worth checking.

**SQL Server started, but every login failed.** The container log showed:

```
Login failed for user 'sa'. Reason: An error occurred while evaluating the password.
```

repeated thirty times. The `sa` password the container started with wasn't usable, so every connection was refused. The cause was the password secret. Re-creating it carefully (typed rather than pasted, no leading or trailing spaces, and avoiding `;`, quotes and `$`, which cause trouble in connection strings and shells) fixed it, and the guard step now catches a missing secret straight away.

**The `.dacpac` didn't exist.** `Could not find a part of the path '.../VideoStore.Database/bin/Release/VideoStore.Database.dacpac'`. The database project had never been added to the solution file. Locally I'd always built it by name (`dotnet build VideoStore.Database`), so I never noticed; `dotnet build` at the root only builds what the solution lists. The clue was in the restore lines at the top of every log: only two projects were ever mentioned.

```
dotnet sln VideoStore.slnx add VideoStore.Database\VideoStore.Database.sqlproj
```

**Along the way:** two `CS8600` nullable warnings in `SqlDataAccess` were fixed so a missing connection string fails with a clear message, and a vulnerability warning for the `Microsoft.OpenApi` package came up in the build output.

The lesson from all of it: **build locally exactly the way CI does** (`dotnet build -c Release` from the repo root) before pushing. Most of these would have shown up on my PC first.

## Reading the results

On GitHub, the **Actions** tab lists every run. Click one, then the `build-and-test` job, to see each step's output: the smoke test's PASS and FAIL lines are in the **Smoke test film CRUD** step. A green tick also appears next to each commit, and on pull requests.

A badge at the top of the repo's `README.md` shows the latest result:

```markdown
![CI](https://github.com/ikmcn/VideoStore/actions/workflows/ci.yml/badge.svg)
```

## What's next

The pipeline is the backbone; new kinds of test slot into it as they arrive:

- **Unit tests** for the rental service: a `dotnet test` step after the build.
- **Integration tests** with `WebApplicationFactory` and Testcontainers: another `dotnet test`.
- **Newman** running the Postman collection, in place of (or alongside) the smoke test.

And one bit of housekeeping: the green run carries a warning that Node.js 20 is deprecated for `actions/checkout@v4` and `actions/setup-dotnet@v4`. Moving both to their newer major versions clears it.

{% endraw %}
