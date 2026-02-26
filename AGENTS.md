# AGENTS.md

## Cursor Cloud specific instructions

### Overview

SecurePay API is a .NET 10 ASP.NET Core Web API for secure money transfers, backed by Oracle XE 21c (Docker). It also serves a static Web UI from `wwwroot/index.html`. There are no automated tests in this repository.

### Prerequisites (already installed by VM snapshot)

- .NET 10 SDK (`$HOME/.dotnet`, added to PATH via `~/.bashrc`)
- Docker (with `fuse-overlayfs` storage driver and `iptables-legacy` for nested-container support)

### Starting services

1. **Docker daemon** (must start before Oracle):
   ```
   sudo dockerd &>/tmp/dockerd.log &
   sleep 3
   sudo chmod 666 /var/run/docker.sock
   ```

2. **Oracle XE 21c** — if the container already exists, just `docker start oracle-xe`. Otherwise:
   ```
   docker run -d --name oracle-xe -p 1521:1521 -p 5500:5500 \
     -e ORACLE_PASSWORD=Gamze_12345 -e ORACLE_CHARACTERSET=AL32UTF8 \
     -v oracle-data:/var/lib/docker/volumes/oracle-data \
     gvenzl/oracle-xe:21-slim
   ```
   Wait for `DATABASE IS READY TO USE!` in `docker logs oracle-xe` before proceeding.

3. **Database schema** — tables and stored procedures are documented in `README.md`. Run them via `sqlplus` inside the container:
   ```
   docker exec oracle-xe sqlplus -s SYSTEM/Gamze_12345@//localhost:1521/XE @/tmp/init_db.sql
   ```
   The schema is idempotent (`CREATE OR REPLACE` for procedures); tables will error harmlessly if they already exist.

4. **SecurePay API** (development mode):
   ```
   cd SecurePay.Api && dotnet run --launch-profile http
   ```
   Listens on `http://localhost:5022`. Swagger at `/swagger`, Web UI at `/`.

### Gotchas

- The connection string password in `appsettings.json` is `Gamze_12345` — this must match the `ORACLE_PASSWORD` used when creating the Docker container.
- The `IDX_ACCOUNTS_NUMBER` index creation will fail with ORA-01408 if the ACCOUNTS table already has a UNIQUE constraint on `AccountNumber` — this is harmless.
- No lint, test, or CI configuration exists in this repo. The only verification is `dotnet build`.
- `Oracle.ManagedDataAccess.Core` requires the Oracle container to be running and the schema to exist before API calls will succeed; the app starts even without a DB connection but API calls will return 500 errors.
