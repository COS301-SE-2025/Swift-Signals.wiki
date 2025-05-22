# Swift Signals Architecture

Swift Signals uses a modern, micro-services based architecture in its design. This allows us to easily scale components of the system independently from one another, and improves the maintainability of the system overall.

## Overview

The system is composed of the following core micro-services:

- **Frontend**: A web interface built with React and Vite.
- **API Gateway**: A Go-based service that routes requests to backend services and enforces basic request handling and aggregation.
- **User Service**: Handles authentication and user management, with JWT-based login/signup functionality.
- **Simulation Service**: Interfaces with SUMO to simulate traffic scenarios.
- **AI/Optimization Service**: Applies machine learning or heuristic algorithms to generate optimized traffic signal strategies.
- **Metrics Service**: Collects and serves statistics about simulation runs and AI performance.
- **Controller Service**: Acts as a coordinator between the Simulation Service and the AI Service, ensuring smooth data flow and trigger sequencing.

## High-Level Diagram
![Architecture Diagram](path/to/image.png)

> All services communicate via HTTP or gRPC, with a focus on separation of concerns and loose coupling.

## Key Design Principles

- **Scalability**: Each service can be scaled independently.
- **Modularity**: Clear separation of responsibilities.
- **Extensibility**: Easy to add new AI modules or plug in different simulation engines.
- **Security**: JWT-based authentication, role-based access to simulations and results.

---

