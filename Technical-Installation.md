# Getting Started

## Introduction

Swift Signals is a comprehensive traffic optimization system designed to analyze traffic patterns, simulate intersection performance, and optimize traffic light timing using artificial intelligence algorithms. 

The system consists of multiple components that need to be installed and configured:
- **Frontend Application**: React-based web interface for traffic monitoring and control
- **Backend API-Gateway**: RESTful API service handling frontend and microservice communication
- **Backend Microservices**: GRPC microservices handling traffic data processing and AI algorithms
- **Databases**: Data storage for user management and traffic intersections, simulations, and optimization results
- **Container Orchestration**: Docker-based deployment for consistent environments

This guide will walk you through the installation process for development and production environments across different operating systems (Windows, macOS, and Linux).

## Prerequisites

Before installing Swift Signals, ensure you have the following software installed on your system:

### Git
- **Windows**: Git 2.42.0+ (Download from [git-scm.com](https://git-scm.com/download/win))
- **macOS**: Git 2.42.0+ (Install via Homebrew: `brew install git` or Xcode Command Line Tools)
- **Linux**: Git 2.42.0+ (Install via package manager: `sudo apt install git` or `sudo yum install git`)

### Docker
- **Windows**: Docker Desktop 4.24.0+ (Download from [docker.com](https://www.docker.com/products/docker-desktop))
- **macOS**: Docker Desktop 4.24.0+ (Download from [docker.com](https://www.docker.com/products/docker-desktop) or install via Homebrew: `brew install --cask docker`)
- **Linux**: Docker Engine 24.0.0+ and Docker Compose 2.21.0+
  ```bash
  # Ubuntu/Debian
  sudo apt update
  sudo apt install docker.io docker-compose-v2
  
  # CentOS/RHEL/Fedora
  sudo yum install docker docker-compose
  ```

### Docker Compose
- **Windows/macOS**: Included with Docker Desktop
- **Linux**: Docker Compose 2.21.0+
  ```bash
  # If not installed with Docker
  sudo curl -L "https://github.com/docker/compose/releases/download/v2.21.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
  sudo chmod +x /usr/local/bin/docker-compose
  ```

## Installation

### Clone the Swift Signals repository

```bash
git clone https://github.com/your-organization/SwiftSignals.git
cd SwiftSignals
```

### For Development

#### Move to the development directory

```bash
cd deployments/development
```

#### Copy the environment variables

**Windows (Command Prompt):**
```cmd
copy .env.Example .env
```

**Windows (PowerShell):**
```powershell
Copy-Item .env.Example .env
```

**macOS/Linux:**
```bash
cp .env.Example .env
```

#### Edit environment variables (Optional)

Before building, you may want to customize the environment variables in the `.env` file:

**Windows:**
```cmd
notepad .env
```

**macOS:**
```bash
nano .env
# or
vim .env
# or
code .env  # if VS Code is installed
```

**Linux:**
```bash
nano .env
# or
vim .env
# or
gedit .env  # for GUI editor
```

#### Build using Docker Compose

```bash
docker-compose up -d --build
```

#### Build using Kubernetes

```bash
# Coming soon...
# Kubernetes deployment manifests will be available in future releases
```

#### Visit the application

Once the containers are running, visit the application at:
- Development URL: [http://localhost:80](http://localhost:3000)
- API Documentation: [http://localhost:9090/docs](http://localhost:9090/docs)

#### Verify installation

Check if all services are running:

```bash
docker-compose ps
```

View application logs:

```bash
docker-compose logs -f
```

## Deployment

### For Production

#### Move to the production directory

```bash
cd deployments/production
```

#### Copy the environment variables

**Windows (Command Prompt):**
```cmd
copy .env.Example .env
```

**Windows (PowerShell):**
```powershell
Copy-Item .env.Example .env
```

**macOS/Linux:**
```bash
cp .env.Example .env
```

#### Configure production environment variables

**Important**: Before deploying to production, update the `.env` file with appropriate production values:

```bash
# Edit the .env file with production-specific configurations
# - Database credentials
# - API keys
# - Security tokens
# - Domain names
# - SSL certificates
```

#### Deploy using Docker Compose

```bash
docker-compose up -d --build
```

#### Build using Kubernetes

```bash
# Coming soon...
# Production-ready Kubernetes deployment with Helm charts
# will be available in future releases
```

#### Production verification

Verify all services are running correctly:

```bash
docker-compose ps
docker-compose logs --tail=100
```

## Troubleshooting

### Common Issues

**Port conflicts:**
```bash
# Check which process is using the port
# Windows
netstat -ano | findstr :80

# macOS/Linux
lsof -i :90
```

**Permission issues (Linux):**
```bash
# Add user to docker group
sudo usermod -aG docker $USER
# Log out and back in for changes to take effect
```

**Container build failures:**
```bash
# Clean up Docker resources
docker system prune -a
docker-compose down --volumes
docker-compose up -d --build
```

## Next Steps

- Review the [User manual](docs/user-manual.md)
- Check out the [api contracts](docs/contracts.md)
- Read the [Coding Standards](docs/coding-standards.md)
- Read the [Branching Strategy](docs/branching-strategy.md)
