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
