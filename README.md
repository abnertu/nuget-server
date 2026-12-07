# Lightweight NuGet and Symbol Server

Private NuGet and symbol server: a BaGetter checkout with PostgreSQL metadata and filesystem package storage.

## What it does

- `make publish` builds the [BaGetter](https://github.com/bagetter/BaGetter) submodule into `bin/`.
- PostgreSQL holds the package metadata. The `data/` directory holds the package files.
- The server reads packages that it does not have from nuget.org and caches them.
- The root `appsettings.json` is the only configuration file. Each publish copies it into `bin/`.

## Install

Requirements:

- .NET 9 SDK
- GNU Make
- PostgreSQL

Clone the repository with its submodule:

```sh
git clone --recurse-submodules https://github.com/abnertu/nuget-server.git
cd nuget-server
```

Create the PostgreSQL user and database:

```sh
psql -U postgres -h localhost -p 5432 -f ./migrations/setup.sql
```

The script and `appsettings.json` hold the same development password.
Change the password in both files before you use the server outside a local machine.

## Usage

Publish BaGetter, then start the server:

```sh
make prun
```

BaGetter applies its database migrations when the server starts.
The server listens on `http://localhost:8080`.

| Command | Action |
| --- | --- |
| `make publish` | Publish BaGetter into `bin/` and copy `appsettings.json` |
| `make prun` | Publish, then run the server |
| `make run` | Run the published server from `bin/` |
| `make clean` | Remove the build output and `bin/` |

Push a package:

```sh
dotnet nuget push package.1.0.0.nupkg --source http://localhost:8080/v3/index.json
```

## Configuration

Edit `appsettings.json`, then run `make publish` again.

| Setting | Default | Purpose |
| --- | --- | --- |
| `Kestrel:Endpoints:Http:Url` | `http://localhost:8080` | Listen address |
| `Database:ConnectionString` | Database `nuget`, user `bagetter`, on `localhost:5432` | PostgreSQL connection |
| `Storage:Path` | `../data`, relative to `bin/` | Package storage |
| `ApiKey` | Empty | Key that a client must send to push a package |
| `Mirror:PackageSource` | `https://api.nuget.org/v3/index.json` | Upstream source for packages that the server does not have |
| `HealthCheck:Path` | `/health` | Health endpoint |

With an empty `ApiKey`, each client that can connect can push packages.
Set `ApiKey` before you open the server to other machines.

## Add the source to a client

On Windows, add the source to `$HOME/AppData/Roaming/NuGet/NuGet.Config`.
Replace `<host>` with the server address:

```xml
<packageSources>
    <add key="private" value="http://<host>:8080/v3/index.json" allowInsecureConnections="True" />
</packageSources>
```

## Restore existing packages

When the server runs, push the packages under `data/packages` into the package index again:

```sh
dotnet nuget push "data/packages/**/*.nupkg" \
  --source http://localhost:8080/v3/index.json \
  --skip-duplicate
```

## Register as a Windows service

1. Install [Servy](https://github.com/aelassas/servy):

    ```sh
    winget install aelassas.Servy
    ```

2. Open the Servy GUI.
3. Create a service that runs `dotnet BaGetter.dll` with `bin/` as its working directory.
