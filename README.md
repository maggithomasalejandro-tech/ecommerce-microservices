# E-Commerce Microservices

A microservices-based e-commerce backend built with Spring Boot 3 and Java 21,
developed as part of my backend development portfolio.

I built this to get hands-on experience with distributed systems and microservices
architecture, focusing on real-world patterns used by companies like Netflix and Amazon.

## Architecture

The system is divided into 5 independent services:

| Service | Port | Responsibility |
|---------|------|----------------|
| Eureka Server | 8761 | Service registry and discovery |
| API Gateway | 8080 | Single entry point, request routing |
| User Service | 8081 | User registration and management |
| Product Service | 8082 | Product catalog and stock management |
| Order Service | 8083 | Order processing |

## How it works

Every request goes through the API Gateway on port 8080.
The gateway looks up the target service in Eureka and routes the request automatically.
Each service has its own in-memory H2 database, running completely independently.

## Tech Stack

- Java 21
- Spring Boot 3.5
- Spring Cloud Gateway
- Netflix Eureka (Service Discovery)
- Spring Data JPA + Hibernate
- H2 (in-memory database)
- Maven

## Running locally

Start the services in this order:

1. `eureka-server` → http://localhost:8761
2. `user-service`
3. `product-service`
4. `order-service`
5. `api-gateway`

## API Endpoints

All requests go through port 8080 (API Gateway).

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Register a new user |
| GET | `/api/users` | List all users |
| GET | `/api/users/{id}` | Get user by ID |
| DELETE | `/api/users/{id}` | Delete user |

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/products` | Create a product |
| GET | `/api/products` | List all products |
| GET | `/api/products/{id}` | Get product by ID |
| GET | `/api/products/search?name=X` | Search products |
| PUT | `/api/products/{id}/stock?quantity=X` | Update stock |
| DELETE | `/api/products/{id}` | Delete product |

### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/orders?userId=X&productId=X&quantity=X&productPrice=X` | Create an order |
| GET | `/api/orders/{id}` | Get order by ID |
| GET | `/api/orders/user/{userId}` | Get orders by user |
| PUT | `/api/orders/{id}/status?status=X` | Update order status |

## Example requests

Register a user:
```json
POST /api/users
{
    "name": "Thomas Maggi",
    "email": "thomas@gmail.com",
    "password": "123456"
}
```

Create a product:
```json
POST /api/products
{
    "name": "Laptop",
    "description": "Gaming laptop",
    "price": 999.99,
    "stock": 10
}
```

Place an order:
```
POST /api/orders?userId=1&productId=1&quantity=2&productPrice=999.99
```

## Author

Thomas Alejandro Maggi — [GitHub](https://github.com/maggithomasalejandro-tech) · [LinkedIn](https://www.linkedin.com/in/thomas-maggi/)