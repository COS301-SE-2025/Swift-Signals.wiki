This document defines the service contracts for all microservices in the Swift Signals system. It includes gRPC specifications for internal services and REST specifications for the API Gateway.

## Services Overview
| Service Name        | Description                                              | Protocol  | Public? |
|:-------------------:|:---------------------------------------------------------|:---------:|:-------:|
| `user-service` | Handles user registration, login, and admin privileges   | gRPC      | ❌      |
| `intersection-service`| Handles intersection creation, fetching and storing              | gRPC      | ❌      |
| `simulation-service`| Runs intersection simulations             | gRPC      | ❌      |
| `optimization-service`        | Optimises simulations using AI models    | gRPC      | ❌      |
| `api-gateway`       | Single entry point for frontend requests (REST → gRPC)   | REST/gRPC | ✅      |


## user-service

### Overview
Handles user account creation, login, and access control. Only this service interacts with the user database and JWT creation.

### Proto File: [user.proto](../blob/main/protos/user.proto)
```proto
service UserService {
  rpc RegisterUser(RegisterUserRequest) returns (UserResponse);
  rpc LoginUser(LoginUserRequest) returns (LoginUserResponse);
  rpc LogoutUser(UserIDRequest) returns (google.protobuf.Empty);

  rpc GetUserByID(UserIDRequest) returns (UserResponse);
  rpc GetUserByEmail(GetUserByEmailRequest) returns (UserResponse);
  rpc GetAllUsers(GetAllUsersRequest) returns (stream UserResponse);
  rpc UpdateUser(UpdateUserRequest) returns (UserResponse);
  rpc DeleteUser(UserIDRequest) returns (google.protobuf.Empty);

  rpc GetUserIntersectionIDs(UserIDRequest)
      returns (stream IntersectionIDResponse);
  rpc AddIntersectionID(AddIntersectionIDRequest)
      returns (google.protobuf.Empty);
  rpc RemoveIntersectionIDs(RemoveIntersectionIDRequest)
      returns (google.protobuf.Empty);

  rpc ChangePassword(ChangePasswordRequest) returns (google.protobuf.Empty);
  rpc ResetPassword(ResetPasswordRequest) returns (google.protobuf.Empty);

  rpc MakeAdmin(AdminRequest) returns (google.protobuf.Empty);
  rpc RemoveAdmin(AdminRequest) returns (google.protobuf.Empty);
}
```

### Testing
```md
/user-service
├── /cmd
├── /internal
│   ├── /handler
│   │   ├── /test        //unit tests for handler layer
│   │   └── handler.go
│   ├── /service
│   │   ├── /test        //unit tests for service layer 
│   │   ├── contract.go
│   │   └── service.go
│   ├── /db
│   │   ├── /test        //unit tests for db layer
│   │   ├── contract.go
│   │   └── repository.go
│   └── /test            //integration tests for user-service
│       
```

## intersection-service

### Overview
Handles creation and management of intersection instances.

### Proto File: [intersection.proto](../blob/main/protos/intersection.proto)
```proto
service IntersectionService {
  rpc CreateIntersection(CreateIntersectionRequest)
      returns (IntersectionResponse);
  rpc GetIntersection(IntersectionIDRequest) returns (IntersectionResponse);
  rpc GetAllIntersections(GetAllIntersectionsRequest)
      returns (stream IntersectionResponse);
  rpc UpdateIntersection(UpdateIntersectionRequest)
      returns (IntersectionResponse);
  rpc DeleteIntersection(IntersectionIDRequest) returns (google.protobuf.Empty);
  rpc PutOptimisation(PutOptimisationRequest) returns (PutOptimisationResponse);
}
```
### Testing
```md
/intersection-service
├── /cmd
├── /internal
│   ├── /handler
│   │   ├── /test        //unit tests for handler layer
│   │   └── handler.go
│   ├── /service
│   │   ├── /test        //unit tests for service layer 
│   │   ├── contract.go
│   │   └── service.go
│   ├── /db
│   │   ├── /test        //unit tests for db layer
│   │   ├── contract.go
│   │   └── repository.go
│   └── /test            //integration tests for intersection-service
│       
```

## simulation-service

### Overview
Handles running simulations of intersections.

### Proto File: [simulation.proto](../blob/main/protos/simulation.proto)
```proto
service SimulationService {
  rpc GetSimulationResults(SimulationRequest)
      returns (SimulationResultsResponse);
  rpc GetSimulationOutput(SimulationRequest) returns (SimulationOutputResponse);
}
```


## optimisation-service

### Overview
Receives simulation parameters and performs optimization using AI.

### Proto File: [optimisation.proto](../blob/main/protos/optimisation.proto)
```proto
service OptimisationService {
  rpc RunOptimisation(OptimisationParameters) returns (OptimisationParameters);
}
```

## api-gateway

### Overview
The only public-facing service. Handles REST requests from the frontend, translates them to gRPC requests for backend services, and returns responses.

### Authentication
Required for all endpoints (except signup/login): **JWT Bearer token**

### REST Endpoints
| Endpoint                     | Method | Description                                           | Input (Request Body)            | Output (Response)                |
|------------------------------|--------|-------------------------------------------------------|---------------------------------|----------------------------------|
| /admin/users                 | GET    | Retrieves a paginated list of all users.              | N/A                             | model.User array                 |
| /admin/users/{id}            | GET    | Retrieves a user by their ID.                         | N/A                             | model.User                       |
| /admin/users/{id}            | PATCH  | Updates a user's details by their ID.                 | model.UpdateUserRequest         | model.User                       |
| /admin/users/{id}            | DELETE | Deletes a user by their ID.                           | N/A                             | No Content (204)                 |
| /intersections               | GET    | Retrieves all intersections associated with the user. | N/A                             | model.Intersections              |
| /intersections               | POST   | Creates a new intersection.                           | model.CreateIntersectionRequest | model.CreateIntersectionResponse |
| /intersections/{id}          | GET    | Retrieves a single intersection by its ID.            | N/A                             | model.Intersection               |
| /intersections/{id}          | PATCH  | Partially updates an existing intersection.           | model.UpdateIntersectionRequest | model.Intersection               |
| /intersections/{id}          | DELETE | Deletes an intersection by its ID.                    | N/A                             | No Content (204)                 |
| /intersections/{id}/optimise | GET    | Generates and returns optimized simulation data.      | N/A                             | model.SimulationResponse         |
| /intersections/{id}/optimise | POST   | Runs an optimization for an intersection.             | N/A                             | model.OptimisationResponse       |
| /intersections/{id}/simulate | GET    | Generates and returns simulation data.                | N/A                             | model.SimulationResponse         |
| /login                       | POST   | Authenticates a user and returns a token.             | model.LoginRequest              | model.LoginResponse              |
| /logout                      | POST   | Invalidates the user's session or token.              | N/A                             | model.LogoutResponse             |
| /me                          | GET    | Retrieves the profile of the authenticated user.      | N/A                             | model.User                       |
| /me                          | PATCH  | Updates the profile of the authenticated user.        | model.UpdateUserRequest         | model.User                       |
| /me                          | DELETE | Deletes the profile of the authenticated user.        | N/A                             | No Content (204)                 |
| /register                    | POST   | Registers a new user.                                 | model.RegisterRequest           | model.RegisterResponse           |
| /reset-password              | POST   | Resets a user's password.                             | model.ResetPasswordRequest      | model.ResetPasswordResponse      |

### Testing
```md
/api-gateway
├── /cmd
├── /internal
│   ├── /handler
│   │   ├── /test        //unit tests for handler layer
│   │   └── ...
│   ├── /service
│   │   ├── /test        //unit tests for service layer 
│   │   └── ...
│   ├── /client
│   │   ├── /test        //unit tests for client layer
│   │   └── ...
│   └── /test            //integration tests for api-gateway
│       
```

## Uniform Error Handling
```go
type ServiceError struct {
	Code    ErrorCode      `json:"code"`
	Message string         `json:"message"`
	Cause   error          `json:"-"` 
	Context map[string]any `json:"context,omitempty"`
}

const (
	ErrValidation    ErrorCode = "VALIDATION_ERROR"
	ErrNotFound      ErrorCode = "NOT_FOUND"
	ErrAlreadyExists ErrorCode = "ALREADY_EXISTS"
	ErrUnauthorized  ErrorCode = "UNAUTHORIZED"
	ErrForbidden     ErrorCode = "FORBIDDEN"
	ErrConflict      ErrorCode = "CONFLICT_ERROR"
	ErrUnavailable   ErrorCode = "UNAVAILABLE_ERROR"
	ErrDatabase      ErrorCode = "DB_ERROR"
	ErrInternal      ErrorCode = "INTERNAL_ERROR"
	ErrExternal      ErrorCode = "EXTERNAL_ERROR"
)
```

## Notes
- All internal services communicate using **gRPC**
- External clients use a **REST API** via the API Gateway
- Fields and message formats follow `.proto` definitions
- All endpoints are secured with **JWT auth**
- Admin-only actions (e.g., banning users) are restricted by role

