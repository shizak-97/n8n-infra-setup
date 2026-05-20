# Production-Grade Containerized n8n Infrastructure

A decoupled, secure, and resilient orchestration infrastructure built using Docker Compose. This project transitions a standard automation instance away from a volatile, temporary internal state into an enterprise-ready architecture backed by an isolated PostgreSQL database with continuous persistent volumes.

## Architecture & Core Features
- **Decoupled System Topology:** Separates the execution engine (n8n) from the storage tier (PostgreSQL) into isolated, dedicated containers.
- **Data Persistence Security:** Configures isolated Docker Volumes (db_storage and n8n_storage) to anchor configuration states and database engines independently, preventing data loss during system reboots or container upgrades.
- **Isolated Private Network:** Locks containers within a dedicated internal bridge network, completely hidden from unauthorized external port sniffing.
- **Predictable Boot Dependencies:** Implements custom healthcheck pulses to guarantee the workflow engine never initializes before the database backend confirms a fully ready state.

## Tech Stack Used
- **Containerization & Orchestration:** Docker, Docker Compose
- **Database Engine:** PostgreSQL 16 (Alpine Distribution)
- **Workflow Automation:** n8n Architecture
- **Configuration Management:** Environment Variables (.env)

## Deployment Instructions

1. Clone this repository onto your machine:
   git clone <your-repository-url-will-go-here>
   cd n8n-infra-setup

2. Initialize your local environment configurations:
   - Copy the example environment file to create a live env file
   - Open the new .env file and input your unique usernames, passwords, and custom encryption keys.

3. Spin up the stack:
   docker compose up -d

4. Access the platform:
   Open your browser and navigate to http://localhost:5678 to access your self-hosted automation instance.