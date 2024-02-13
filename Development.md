# Getting Started

The project's workflow is designed to accommodate developers who prefer working in a Docker environment or locally on their machines.

## Prerequisites
Before starting, install the following tools:
 - Node v18+
 - [Docker](https://docs.docker.com/get-docker/) - We use Docker to develop and package our applications.
 - GNU Make - Make provides developers with an interface to interact with projects and their tools, allowing the project to scale without requiring developers to relearn commands.

## Setup
Simply install dependencies across all projects by running:

```shell
make install
```

## Launching Projects
1. In all app projects, there is a `.env.example` file. **COPY** this file, name it `.env`, and customize it. You should only have to change the ports to make it runnable on your machine.


2. Choose how you want to run the applications.

You may choose to run all applications in Docker using:
```
make dev
```

**OR** launch each manually by changing the directory to each project in "apps/" and running:
```
npm run start:dev
```
