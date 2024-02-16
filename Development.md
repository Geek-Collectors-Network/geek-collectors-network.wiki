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

**OR** launch each manually by changing the directory to each project in "apps/" and running:
```
npm run start:dev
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

