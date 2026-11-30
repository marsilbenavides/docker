# Immich Self-Hosted Setup

This project provides a Docker Compose configuration for running **Immich**, a high-performance, self-hosted photo and video management solution.

## Prerequisites

- **Docker** and **Docker Compose** installed on your system.
- **NVIDIA Drivers** and **NVIDIA Container Toolkit** (required for GPU-accelerated machine learning).

## Setup Instructions

Follow these steps to get the project running:

### 1. Prepare Local Directories
Before starting the containers, you need to create the local directories used for data storage and the database. Run the following command in the project root:

```bash
mkdir -p /home/marsilbenavides/immich/library /home/marsilbenavides/immich/postgres
```

### 2. Launch the Project
Use Docker Compose to pull the images and start the services in detached mode:

```bash
docker compose up -d
```

### 3. Access the Application
Once the containers are running, you can access the Immich web interface at:
`http://localhost:2283`

## Service Overview

- **immich-server**: The main application container.
- **immich-machine-learning**: Handles facial recognition and object detection (configured for NVIDIA GPU).
- **redis**: Provides caching and message brokering.
- **database**: A PostgreSQL database with the `pgvector` extension for metadata and vector storage.

## Management Commands

- **View Logs**: `docker compose logs -f`
- **Stop Services**: `docker compose down`
- **Restart Services**: `docker compose restart`
