# 🚦Swift Signals Architecture

Swift Signals uses a modern, micro-services based architecture in its design. This allows us to easily scale components of the system independently from one another, and improves the maintainability of the system overall.

## 🧩 Overview

The system is composed of the following core micro-services:

- **Frontend**: A web interface built with React and Vite.
- **API Gateway**: A Go-based service that routes requests to backend services and enforces basic request handling and aggregation.
- **User Service**: Handles authentication and user management, with JWT-based login/signup functionality.
- **Simulation Service**: Interfaces with SUMO to simulate traffic scenarios.
- **AI/Optimization Service**: Applies machine learning or heuristic algorithms to generate optimized traffic signal strategies.
- **Metrics Service**: Collects and serves statistics about simulation runs and AI performance.
- **Controller Service**: Acts as a coordinator between the Simulation Service and the AI Service, ensuring smooth data flow and trigger sequencing.

## 🖼️ High-Level Diagram
![Architecture Diagram](path/to/image.png)

```mermaid 
---
icons:
    - name: carbon
      url: https://unpkg.com/@iconify-json/carbon/icons.json
---
architecture-beta

    group userGroup(server)[User Service]
    group simGroup(server)[Simulation Service]
    group aiGroup(server)[Optimisation Service]
    group metGroup(server)[Metrics Service]

    service fe     (disk) [Frontend]
    service api    (internet) [API Gateway]
    service user   (internet) [User Auth] in userGroup
    service userDB (database) [UserDB] in userGroup
    service sim    (internet) [Simulation] in simGroup
    service simDB  (database) [SimDB] in simGroup
    service opt    (internet) [Optimisation] in aiGroup
    service con    (internet) [Controller]
    service met    (internet) [Metrics] in metGroup
    service metDB  (database) [StatsDB] in metGroup
    junction jL
    junction jLL
    junction jR

    fe: B -- T : api
    api: L -- R : jL
    jLL: R -- L : jL
    api: R -- L : jR
    api: B -- T : sim
    sim: B -- T : simDB
    jL: B -- T : user
    user: B -- T : userDB
    jR: B -- T : con
    jLL : B -- T : met
    met : B -- T : metDB
    sim: R -- L : con
    con: R -- L : opt
```


> All services communicate via HTTP or gRPC, with a focus on separation of concerns and loose coupling.

## 🎯 Key Design Principles

- **Scalability**: Each service can be scaled independently.
- **Modularity**: Clear separation of responsibilities.
- **Extensibility**: Easy to add new AI modules or plug in different simulation engines.
- **Security**: JWT-based authentication, role-based access to simulations and results.

---

## 🔄 Sequence Diagram of Optimisation Request
```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Gateway
    participant CTRL as Controller Service
    participant SIM as Simulation Service
    participant AI as AI Optimization Service
    User ->> FE: Click "Optimise"
    FE ->> API: POST /optimise
    API ->> CTRL: Forward request
    CTRL ->> SIM: GET /simulation/:id
    SIM -->> CTRL: Return simulation data
    CTRL ->> AI: Send data for optimization
    AI ->> AI: Run optimization algorithm
    AI -->> CTRL: Return optimized data
    CTRL ->> SIM: POST /simulation/:id/update
    CTRL ->> API: Notify optimization done
    API -->> FE: Optimization complete
    FE ->> API: GET /simulation/:id
    API ->> SIM: Forward data request
    SIM -->> API: Return updated simulation
    API -->> FE: Return simulation data
```