# Hello Service Docker

A simple Spring Boot REST API packaged with Docker.

## Features

- Spring Boot REST API
- Dockerized application
- Maven build support
- Simple Hello endpoint

## Prerequisites

- Java 21
- Maven
- Docker

## Build the application

```bash
mvn clean package
```

## Build the Docker image

```bash
docker build -t hello-service-docker .
```

## Run the container

```bash
docker run -p 8051:8051 hello-service-docker
```

## Project Structure

- `src/` – Application source code
- `Dockerfile` – Docker image configuration
- `pom.xml` – Maven project configuration