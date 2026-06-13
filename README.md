# Wallet Service Backend

A backend REST API for a digital wallet application built with Java 17 and Spring Boot. Supports user registration, wallet management, and secure fund transfers with JWT-based authentication.

---

## Tech Stack

- **Java 17**
- **Spring Boot 3**
- **Spring Security + JWT**
- **Hibernate / JPA**
- **PostgreSQL**
- **Maven**
- **Swagger / OpenAPI**

---

## Features

- User registration and login with JWT authentication
- Wallet creation per user
- Real-time balance check
- Deposit and withdrawal operations
- Secure fund transfer between wallets (atomic transactions)
- Structured exception handling and consistent API error responses
- Input validation on all endpoints
- API documentation via Swagger UI

---

## Getting Started

### Prerequisites

- Java 17+
- PostgreSQL
- Maven

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/bhavyasrirayala/WalletServiceBackend.git
   cd WalletServiceBackend
   ```

2. **Configure the database**

   Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/walletdb
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access Swagger UI**
   ```
   http://localhost:8080/swagger-ui/index.html
   ```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and get JWT token |
| GET | `/api/wallet/balance` | Check wallet balance |
| POST | `/api/wallet/deposit` | Deposit funds |
| POST | `/api/wallet/withdraw` | Withdraw funds |
| POST | `/api/wallet/transfer` | Transfer funds to another wallet |

> All wallet endpoints require a valid JWT token in the `Authorization: Bearer <token>` header.

---

## Project Structure

```
src/
├── main/
│   ├── java/com/walletservice/
│   │   ├── controller/       # REST controllers
│   │   ├── service/          # Business logic
│   │   ├── repository/       # Data access layer
│   │   ├── model/            # Entity classes
│   │   ├── dto/              # Request/Response DTOs
│   │   ├── security/         # JWT config and filters
│   │   └── exception/        # Global exception handling
│   └── resources/
│       └── application.properties
```

---

## Author

**Bhavyasri Rayala**  
[LinkedIn](https://www.linkedin.com/in/bhavyasrirayala) | [GitHub](https://github.com/bhavyasrirayala)
