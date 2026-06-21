# Movie Ticket Booking System

A RESTful backend for a movie ticket booking platform built with Java 21 and Spring Boot 3.3.5. Supports user authentication, seat holds, multiple payment methods, dynamic pricing, discount codes, and refund policies.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.3.5 |
| Build Tool | Maven |
| Persistence | Spring Data JPA + PostgreSQL |
| Security | Spring Security + JWT |
| Test DB | H2 (in-memory) |

## Features

- **Authentication** — JWT-based registration and login with role-based access (USER / ADMIN)
- **Movie & Show Management** — Admin can create movies, shows, theatres, screens, and seats
- **Seat Hold** — Seats are temporarily locked for 10 minutes during checkout; expired holds are released automatically via a scheduler
- **Booking** — Confirm booking from an active seat hold; view booking history; cancel with refund
- **Payment Gateways** — Card, UPI, and Wallet payments via a factory-based strategy
- **Dynamic Pricing** — Four strategies: Regular/Premium × Weekday/Weekend
- **Discount Codes** — Percentage or flat discounts applied at checkout
- **Refund Policies** — Time-based refund rules configurable per show
- **Async Notifications** — Booking confirmed/cancelled events trigger async notification listeners

## Project Structure

```
src/main/java/com/moviebooking/
├── config/          # Security, async, and data initializer config
├── controller/      # REST controllers (Auth, Movie, Show, Booking, SeatHold, Admin)
├── dto/             # Request and response DTOs
├── entity/          # JPA entities
├── enums/           # Status and type enumerations
├── event/           # Spring application events (booking lifecycle)
├── exception/       # Global exception handler and custom exceptions
├── listener/        # Async event listeners for notifications
├── payment/         # Payment gateway interface + Card/UPI/Wallet implementations
├── pricing/         # Pricing strategy interface + 4 implementations
├── refund/          # Refund strategy interface + time-based implementation
├── repository/      # Spring Data JPA repositories
├── scheduler/       # Seat hold expiry scheduler
├── security/        # JWT filter, JWT service, UserDetailsService
└── service/         # Business logic services
```

## API Endpoints

### Auth — `/api/auth`
| Method | Path | Description |
|---|---|---|
| POST | `/register` | Register a new user |
| POST | `/login` | Login and receive JWT token |

### Movies — `/api/movies`
| Method | Path | Description |
|---|---|---|
| GET | `/` | List all movies (paginated) |
| GET | `/{id}` | Get movie by ID |

### Shows — `/api/shows`
| Method | Path | Description |
|---|---|---|
| GET | `/` | List all shows (paginated) |
| GET | `/{id}` | Get show details with seat availability |

### Seat Holds — `/api/seat-holds` *(auth required)*
| Method | Path | Description |
|---|---|---|
| POST | `/` | Hold seats for a show (10-minute lock) |
| DELETE | `/{id}` | Release a seat hold |

### Bookings — `/api/bookings` *(auth required)*
| Method | Path | Description |
|---|---|---|
| POST | `/` | Confirm booking from an active hold |
| PATCH | `/{id}/cancel` | Cancel a booking |
| GET | `/history` | Paginated booking history for current user |

### Admin — `/api/admin` *(ADMIN role required)*
| Resource | Endpoints |
|---|---|
| Cities | `POST /cities`, `GET /cities`, `PUT /cities/{id}`, `DELETE /cities/{id}` |
| Theatres | `POST /theatres`, `GET /theatres`, `PUT /theatres/{id}`, `DELETE /theatres/{id}` |
| Screens | `POST /screens`, `GET /screens`, `PUT /screens/{id}`, `DELETE /screens/{id}`, `POST /screens/{id}/seats` |
| Movies | `POST /movies`, `PUT /movies/{id}`, `DELETE /movies/{id}` |
| Shows | `POST /shows`, `PUT /shows/{id}`, `DELETE /shows/{id}` |
| Pricing Tiers | `POST /pricing-tiers`, `GET /pricing-tiers`, `PUT /pricing-tiers/{id}`, `DELETE /pricing-tiers/{id}` |
| Discount Codes | `POST /discount-codes`, `GET /discount-codes`, `PUT /discount-codes/{id}`, `DELETE /discount-codes/{id}` |
| Refund Policies | `POST /refund-policies`, `GET /refund-policies`, `PUT /refund-policies/{id}`, `DELETE /refund-policies/{id}` |

## Getting Started

### Prerequisites

- Java 21
- Maven 3.8+
- PostgreSQL running on `localhost:5432` with a database named `moviedb`

### Setup

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd MovieTicketBookingSystem
   ```

2. Set environment variables (or rely on the defaults):
   ```bash
   export DB_URL=jdbc:postgresql://localhost:5432/moviedb
   export DB_USERNAME=postgres
   export DB_PASSWORD=your_password
   export JWT_SECRET=your_base64_secret
   ```

3. Build and run:
   ```bash
   mvn clean install      # build and run all tests
   mvn spring-boot:run    # start on port 8080
   ```

### Running Tests

Tests use an H2 in-memory database — no PostgreSQL needed.

```bash
mvn test                              # run all tests
mvn test -Dtest=ClassName             # run a single test class
mvn test -Dtest=ClassName#method      # run a single test method
```

## Design Patterns

| Pattern | Where Used |
|---|---|
| Strategy | Pricing (`PricingStrategy`) and refunds (`RefundStrategy`) |
| Factory | Payment gateway selection (`PaymentGatewayFactory`) |
| Event-driven | Booking lifecycle events with async `@EventListener` |

## Configuration Reference

Key properties in `application.properties`:

```properties
# Database
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/moviedb}
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD:}

# JWT
app.jwt.secret=${JWT_SECRET:...}
app.jwt.expiration=86400000        # 24 hours in ms

# Seat hold expiry
app.hold.duration.minutes=10
```
