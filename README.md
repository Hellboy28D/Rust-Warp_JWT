# Rust-Warp_JWT

🔐 Rust Warp JWT Authentication API

A high-performance authentication and authorization REST API built with Rust, Warp, and JSON Web Tokens (JWT).

This project demonstrates how modern backend services authenticate users, authorize access to protected resources, and build secure middleware using Rust’s powerful type system and asynchronous programming model.

Unlike traditional session-based authentication, this application uses stateless JWT authentication, making it scalable, lightweight, and suitable for cloud-native applications, REST APIs, and microservices.

⸻

📚 Table of Contents

* Overview
* Features
* Tech Stack
* Project Structure
* How JWT Authentication Works
* API Endpoints
* Authentication Flow
* Authorization Flow
* Error Handling
* Running the Project
* Testing the API
* Example Requests
* Project Architecture
* Rust Concepts Used
* Security Features
* Future Improvements
* Learning Outcomes
* License

⸻

📖 Overview

Authentication is one of the most important aspects of backend development.

Every production-grade web application needs a secure mechanism for:

* Identifying users
* Authenticating requests
* Authorizing access to resources
* Protecting sensitive endpoints

This project demonstrates a complete implementation of JWT authentication using the Warp web framework.

Users authenticate by sending their credentials to the login endpoint. After successful authentication, the server generates a signed JWT containing user information and role-based claims.

Every subsequent request includes this token in the Authorization header.

Protected routes verify the token before granting access.

⸻

✨ Features

Authentication

* JWT Token Generation
* JWT Verification
* Secure Bearer Authentication
* Token Expiration
* Custom Claims

Authorization

* Role-Based Access Control (RBAC)
* User Routes
* Admin Routes
* Protected Endpoints

Backend

* Warp HTTP Server
* Async Request Handling
* Middleware-Based Authentication
* JSON Serialization
* Modular Project Structure

Error Handling

* Invalid Credentials
* Missing Authorization Header
* Invalid JWT
* Expired JWT
* Unauthorized Requests
* Permission Errors

⸻

🚀 Tech Stack

Technology	Purpose
Rust	Programming Language
Warp	HTTP Web Framework
Tokio	Async Runtime
JWT	Authentication
jsonwebtoken	Token Generation & Verification
Serde	Serialization
Chrono	Date & Time
thiserror	Error Handling

⸻

📂 Project Structure

rust-warp-jwt-example/
│
├── Cargo.toml
├── Cargo.lock
├── README.md
│
└── src/
    ├── main.rs
    ├── auth.rs
    └── error.rs

⸻

🏗 Architecture

                Client
                  │
                  ▼
          Login Request
                  │
                  ▼
          Verify Credentials
                  │
                  ▼
          Generate JWT Token
                  │
                  ▼
          Return JWT Token
                  │
                  ▼
────────────────────────────────────
Client sends
Authorization:
Bearer <JWT>
                  │
                  ▼
        Authentication Middleware
                  │
                  ▼
         Verify JWT Signature
                  │
                  ▼
        Check Token Expiration
                  │
                  ▼
          Validate User Role
                  │
                  ▼
         Execute Route Handler
                  │
                  ▼
           JSON Response

⸻

🔐 JWT Authentication

This project implements stateless authentication using JSON Web Tokens.

Each token contains:

* User ID
* User Role
* Expiration Timestamp

Example payload:

{
    "sub":"1",
    "role":"Admin",
    "exp":1700000000
}

The payload is digitally signed using the HS512 hashing algorithm.

⸻

👤 User Roles

The application currently supports two roles.

User

Can access

* /user

Cannot access

* /admin

⸻

Admin

Can access

* /user
* /admin

⸻

🔄 Authentication Flow

Step 1

Client sends login credentials.

POST /login

Body

{
    "email":"admin@adminaty.com",
    "pw":"4321"
}

⸻

Step 2

Server validates credentials.

⸻

Step 3

JWT Token is generated.

⸻

Step 4

Client stores the token.

⸻

Step 5

Client sends

Authorization: Bearer eyJhbGc...

⸻

Step 6

Middleware verifies

* Signature
* Expiration
* Role

⸻

Step 7

Protected route executes.

⸻

📡 API Endpoints

Login

POST /login

Request

{
    "email":"user@userland.com",
    "pw":"1234"
}

Response

{
    "token":"eyJhbGc..."
}

⸻

User Endpoint

GET /user

Requires

Authorization:
Bearer <JWT>

Response

Hello User 1

⸻

Admin Endpoint

GET /admin

Requires

Authorization:
Bearer <JWT>

Admin only.

Response

Hello Admin 2

⸻

⚠ Error Responses

Missing Header

{
    "status":"400 Bad Request",
    "message":"no auth header"
}

Invalid Token

{
    "status":"401 Unauthorized",
    "message":"jwt token not valid"
}

Wrong Credentials

{
    "status":"403 Forbidden",
    "message":"wrong credentials"
}

Permission Denied

{
    "status":"401 Unauthorized",
    "message":"no permission"
}

⸻

▶ Running the Project

Clone the repository.

git clone https://github.com/Hellboy28D/Rust-Warp_JWT.git

Move into the project.

cd Rust-Warp_JWT

Build.

cargo build

Run.

cargo run

The server starts on

http://127.0.0.1:8000

⸻

🧪 Testing

Login

curl -X POST \
http://127.0.0.1:8000/login \
-H "Content-Type: application/json" \
-d '{
"email":"admin@adminaty.com",
"pw":"4321"
}'

Use returned token

curl \
http://127.0.0.1:8000/admin \
-H "Authorization: Bearer YOUR_TOKEN"

⸻

🦀 Rust Concepts Demonstrated

This project demonstrates practical usage of

* Ownership
* Borrowing
* Lifetimes
* Traits
* Structs
* Enums
* Modules
* Async Programming
* Futures
* Tokio Runtime
* Error Propagation
* Pattern Matching
* Generic Result Types
* Middleware
* Closures
* Filters
* Smart Pointers (Arc)
* HashMaps
* Serialization
* Deserialization

⸻

🔒 Security Features

* Stateless Authentication
* JWT Tokens
* HS512 Signing Algorithm
* Role-Based Authorization
* Authorization Header Validation
* Token Expiration
* Middleware Authentication
* Custom Error Responses

⸻

📈 Future Improvements

Potential enhancements include

* Password hashing using Argon2
* User registration
* Refresh Tokens
* Logout functionality
* Token blacklisting
* Environment-based JWT secret
* Database integration
* PostgreSQL support
* MongoDB support
* User management APIs
* Email verification
* Password reset
* Docker support
* Kubernetes deployment
* Swagger/OpenAPI documentation
* Unit tests
* Integration tests
* CI/CD pipelines
* Structured logging
* Rate limiting
* HTTPS deployment
* OAuth2 integration
* Multi-factor authentication

⸻

🎯 Learning Outcomes

Building this project provided practical experience with

* Authentication systems
* Authorization middleware
* JWT internals
* Secure API development
* Warp filters
* Async Rust
* Error handling
* REST API architecture
* Modular backend design
* Production-style Rust project organization

⸻

💡 Why JWT?

JWT enables secure and scalable authentication without maintaining server-side sessions.

Advantages include

* Stateless architecture
* Horizontal scalability
* Faster authentication
* Mobile-friendly
* Microservice compatible
* Easy API integration

These characteristics make JWT one of the most widely adopted authentication mechanisms for modern backend systems.

⸻

🤝 Contributing

Contributions are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

Suggestions for new features, bug fixes, and improvements are always appreciated.

⸻

📄 License

This project is licensed under the MIT License.

⸻

👨‍💻 Author

Hellboy

If you found this project helpful, consider giving the repository a ⭐ on GitHub. It helps support the project and encourages further development.

Happy Coding! 🦀🚀
