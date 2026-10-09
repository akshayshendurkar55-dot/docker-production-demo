# Docker Production Demo

A containerized full-stack application built with React, Node.js, Express, Docker, and Docker Compose.

## Overview

This project demonstrates how to containerize a frontend and backend application and run both services together using Docker Compose.

It provides hands-on practice with Docker images, containers, port mapping, service dependencies, and multi-container application workflows.

## Tech Stack

* **Frontend:** React
* **Backend:** Node.js and Express
* **Containerization:** Docker
* **Multi-container management:** Docker Compose

## Project Structure

```text
docker-production-demo/
├── backend/
├── frontend/
├── docker-compose.yml
├── package-lock.json
└── README.md
```

## Run Locally

### Prerequisites

* Docker Desktop installed and running
* Git

### Steps

1. Clone the repository:

```bash
git clone https://github.com/akshayshendurkar55-dot/docker-production-demo.git
```

2. Open the project directory:

```bash
cd docker-production-demo
```

3. Build the images and start both services:

```bash
docker compose up --build
```

4. Open the frontend in your browser:

http://localhost:5173

The backend is configured on port `5000`.

### Stop the Application

Press `Ctrl + C` in the terminal, then run:

```bash
docker compose down
```

## What I Practiced

* Containerizing a full-stack application
* Building Docker images from separate service directories
* Running multiple containers with Docker Compose
* Mapping container ports to local ports
* Defining service dependencies

## Author

Laxmikant Shendurkar

GitHub: https://github.com/akshayshendurkar55-dot
