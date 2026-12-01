
# Threat Model Diagram

## Secure Login Web Application

```mermaid
flowchart TD
    U[User]
    B[Web Browser]
    I((Internet))
    W[Node.js Express Web Server]
    A[Authentication Module]
    H[bcrypt Password Hashing]
    S[Session Manager]
    D[(SQLite Database)]
    E[External npm Packages]

    U -->|Email and Password| B
    B -->|HTTPS Login Request| I
    I --> W
    W --> A
    A --> H
    H -->|Verify Password Hash| D
    A -->|Authentication Result| S
    S -->|Session Cookie| B
    W <-->|Database Queries| D
    E --> W

    subgraph External_Zone
        U
        B
        I
    end

    subgraph Trusted_Server_Zone
        W
        A
        H
        S
    end

    subgraph Protected_Data_Zone
        D
    end
```

## Trust Boundaries

1. Internet boundary: Separates the user's browser from the application server.
2. Application boundary: Separates application processing from protected data.
3. Database boundary: Protects stored user information from unauthorized access.

## External Dependencies

- npm packages
- Node.js runtime
- Internet connection
