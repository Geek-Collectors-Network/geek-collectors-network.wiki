# Prerequisites
Before starting, install the following tools:
 - Node v18+
 - [Docker](https://docs.docker.com/get-docker/) - We use Docker to develop and package our applications.
 - GNU Make - Make provides developers with an interface to interact with projects and their tools, allowing the project to scale without requiring developers to relearn commands.

# Getting Started
1. Install dependencies across all projects by running:

```shell
make install
```

2. **COPY** `.env.example` inside `apps/api/` and `apps/frontend/`, paste a new copy in their respective folders, and customize the ports, if necessary.
    - DO NOT RENAME `.env.example`, otherwise you will remove the file from the repo if you accidentally commit the change.

3. You may choose to run all applications in Docker using:
```
make dev
```

This will build and runs all apps , each in their own container, using docker compose. You can view these with `docker compose ps`.
The apps are:
- `api-dev` - the backend api
- `frontend-dev` - the clientside frontend
- `mysql-dev` - the MySQL database
- `phpmyadmin-dev` - a DB admin app for viewing the database at `localhost:3307`

**OR** launch each manually by changing the directory to each project in "apps/" and running:
```
npm run start:dev
```
... or to run from any directory via setting workspace name:
```
npm run -w apps/api start:dev
```

To view server output run:
```
make logs SERVICE=api-dev
```

To shutdown the apps run:
```
make down
```

# Working on Projects
All development will be done in projects located under apps/ and packages/.

Adding new files to projects must be done within the respective project folder. In most cases, you will never have to add or modify files in the root directory.

# Installing Node Dependencies
Besides running Make/Docker commands, you only need to run commands in the root directory when installing new Node dependencies.

To install a new dependency for a project, you have to add a `-w [path/to/project]` option:
```shell
npm install -w ./apps/frontend -P react react-dom
npm install -w ./apps/api -D @types/helmet
```

# Database

Start up MySQL and phpMyAdmin (alias for `resource`/`resources`) and populate with dummy data:
```
make res
```
Drop all tables by running:
```
make clean-db
```

### Manual database operations

Start manually by running:

```
docker run --rm -v "$(pwd)/docker/mysql/initdb:/docker-entrypoint-initdb.d" -e MYSQL_ROOT_PASSWORD=dev -p 0.0.0.0:3306:3306 --name gcn-mysql mysql:8.3.0
```

If `ctrl-C` doesn't end this you can do so from another terminal by running `docker rm -f gcn-mysql`.

**Recreating the database (locally) i.e. after modifying the schema:** 

Drop tables, then from `/apps/api` run
```
npx --no-install drizzle-kit drop  # may need to do this a few times to clear all migrations 
npm run migrate
```

Then run `make dev` from the home directory.
