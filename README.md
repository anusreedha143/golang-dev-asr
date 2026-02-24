# Golang Dockerized App with CockroachDB

This repository contains a containerized Go application using the Echo framework, connected to a CockroachDB instance. The setup is fully automated using Docker Compose.

## 🚀 Quick Start for New Users

Follow these steps to pull the latest image from Docker Hub and run the application on your local machine.

### 1. Prerequisites
* **Docker Desktop**: Ensure Docker is installed and running on your system.
* **Terminal**: Access to PowerShell (Windows) or Terminal (Mac/Linux).

### 2. Setup Environment Files
Create a new folder on your computer and add the following two files inside it:
#### **File 1: .env**
Create a file named `.env` and paste these values:
```text
PGUSER=root
PGPASSWORD=
PGDATABASE=defaultdb
```

#### **File 2: compose.yaml**
Create a file named `compose.yaml` and paste these values:
```text
version: "3.8"

services:
  rest-server:
    depends_on:
      - roach
    image: anushasreedharala824/golang-dev-asr:latest
    container_name: rest-server
    networks:
      - mynet
    ports:
      - 8888:8080
    environment:
      - PGUSER=${PGUSER}
      - PGPASSWORD=${PGPASSWORD}
      - PGHOST=roach
      - PGPORT=26257
      - PGDATABASE=${PGDATABASE}
    deploy:
      restart_policy:
        condition: on-failure

  roach:
    image: cockroachdb/cockroach:latest-v25.4
    container_name: roach
    hostname: db
    networks:
      - mynet
    ports:
      - 26257:26257
      - 8080:8080
    volumes:
      - roach_data:/cockroach/cockroach-data
    command: start-single-node --insecure

volumes:
  roach_data:

networks:
  mynet:
    driver: bridge
```
### 3. Pull the image
docker pull anushasreedharala824/golang-dev-asr:latest

### 4. In your terminal, navigate to your folder and start the services:
docker compose up -d

### 5. Verify the Services

Health Check: http://localhost:8080/health

DB Admin Console: http://localhost:8080/



