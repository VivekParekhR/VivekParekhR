# DotNet-SecureAuth-API

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat&logo=dotnet)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![GitHub Stars](https://img.shields.io/github/stars/vivekparekh/DotNet-SecureAuth-API?style=social)

A production-ready **.NET 8 Web API** demonstrating **JWT authentication**, **refresh token rotation**, and **role-based access control (RBAC)**. Built as a reference architecture for secure API development.

---

## Features

- **JWT Bearer Authentication** with configurable expiration
- **Refresh Token Rotation** — secure token refresh with automatic revocation
- **Role-Based Authorization** — Admin and User roles with policy enforcement
- **Password Hashing** — BCrypt with salt for secure credential storage
- **Global Exception Handling** — consistent error responses via middleware
- **Swagger/OpenAPI** — interactive API documentation with JWT support
- **Entity Framework Core** — InMemory database for instant demo setup
- **Clean Architecture** — Controllers → Services → Data layer separation
- **CORS** — fully configurable cross-origin policies
- **Model Validation** — DataAnnotations with automatic 400 responses

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | .NET 8 |
| Authentication | JWT Bearer Tokens |
| ORM | Entity Framework Core (InMemory) |
| Password Hashing | BCrypt.Net |
| API Documentation | Swagger / Swashbuckle |
| Architecture | Clean Layered Architecture |

---

## API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| `POST` | `/api/auth/register` | Register a new user | No |
| `POST` | `/api/auth/login` | Login with credentials | No |
| `POST` | `/api/auth/refresh` | Refresh access token | No |
| `GET` | `/api/users` | Get all users | Admin |
| `GET` | `/api/users/{id}` | Get user by ID | User/Admin |

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Setup

```bash
# Clone the repository
git clone https://github.com/vivekparekh/DotNet-SecureAuth-API.git
cd DotNet-SecureAuth-API

# Restore dependencies
dotnet restore SecureAuth.API/SecureAuth.API.csproj

# Run the application
dotnet run --project SecureAuth.API
```

The API will launch at `https://localhost:5001` with Swagger UI at the root URL.

### Default Admin Credentials

| Email | Password |
|-------|----------|
| `admin@secureauth.com` | `Admin@123` |

---

## Usage Examples

### Register a New User

```bash
curl -X POST https://localhost:5001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"fullName": "John Doe", "email": "john@example.com", "password": "Pass@123"}'
```

### Login

```bash
curl -X POST https://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@secureauth.com", "password": "Admin@123"}'
```

### Access Protected Endpoint

```bash
curl -X GET https://localhost:5001/api/users \
  -H "Authorization: Bearer <your_access_token>"
```

---

## Project Structure

```
DotNet-SecureAuth-API/
├── README.md
├── .gitignore
├── SecureAuth.API/
│   ├── SecureAuth.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Controllers/
│   │   ├── AuthController.cs        # Authentication endpoints
│   │   └── UsersController.cs       # User management (protected)
│   ├── Models/
│   │   ├── User.cs                  # User entity
│   │   ├── Role.cs                  # Role constants
│   │   ├── RefreshToken.cs          # Refresh token entity
│   │   └── DTOs/
│   │       ├── LoginRequest.cs
│   │       ├── RegisterRequest.cs
│   │       ├── AuthResponse.cs
│   │       └── RefreshTokenRequest.cs
│   ├── Services/
│   │   ├── IAuthService.cs          # Auth service contract
│   │   ├── AuthService.cs           # Auth business logic
│   │   ├── ITokenService.cs         # Token service contract
│   │   └── TokenService.cs          # JWT & refresh token generation
│   ├── Data/
│   │   └── AppDbContext.cs          # EF Core context with seed data
│   ├── Middleware/
│   │   └── ExceptionMiddleware.cs   # Global error handling
│   └── Extensions/
│       └── ServiceExtensions.cs     # DI registration helpers
```

---

## Security Considerations

- Access tokens expire in **15 minutes** (configurable)
- Refresh tokens expire in **7 days** with rotation on each use
- Used refresh tokens are **automatically revoked**
- Passwords are hashed with **BCrypt** (with salt)
- JWT secret key should be stored in **environment variables** in production
- HTTPS is enforced in production environments

---

## Configuration

All JWT settings are configurable via `appsettings.json`:

```json
{
  "Jwt": {
    "Key": "YourSuperSecretKeyThatIsAtLeast32CharactersLong",
    "Issuer": "SecureAuth.API",
    "Audience": "SecureAuth.Client",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 7
  }
}
```

---


---

## 👤 Author

**Vivek Parekh - Senior Specialist Software Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivek-parekh-3b11a08a/)

---

## 📄 License

**Proprietary & Confidential**

Copyright (c) 2026 Vivek. All rights reserved.

This project and its source code are the exclusive intellectual property of Vivek. Authorized personal viewing on GitHub is permitted strictly for evaluation, peer-review, and educational purposes. 

Unauthorized copying, cloning, downloading, modifying, or distributing of this software via any medium is strictly prohibited. For full legal terms, please refer to the [LICENSE](./LICENSE) file in the root directory.

<p align="center"><i><b>"Building scalable solutions today, architecting intelligent systems for tomorrow."</b></i></p>
