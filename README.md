# Advanced DevOps Task – Docker & CI/CD

## Project Overview

A simple static web application served using Nginx and containerized with Docker.

This project demonstrates basic DevOps practices, including Docker image creation, container execution, and automated CI using GitHub Actions.

## Technologies Used

- Linux (RHEL 9)
- Docker
- Nginx Alpine
- Git & GitHub
- GitHub Actions
- YAML

## Project Structure

```text
Advanced-Task-IEEE/
├── .github/
│   └── workflows/
│       └── ci.yml
├── Dockerfile
├── .dockerignore
├── index.html
└── README.md
```

## Build Docker Image

```bash
docker build -t my-first-app:v1 .
```

## Run Docker Container

```bash
docker run -d --name my-first-container -p 8080:80 my-first-app:v1
```

## Access the Application

Open your browser and visit:

```text
http://localhost:8080
```

## Stop the Container

```bash
docker stop my-first-container
```

## CI/CD

GitHub Actions automatically triggers a Docker image build whenever code is pushed to the `main` branch.

The workflow checks whether the Docker image builds successfully.

Workflow file:

`.github/workflows/ci.yml`

## Author

Abdallah Magdy
