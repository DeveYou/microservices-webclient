# Microservices WebClient Project

This project demonstrates a microservices architecture using Spring Boot and Spring Cloud. It consists of two main microservices, `service-car` and `service-client`, a Discovery Server (Eureka), and a database infrastructure managed via Docker Compose.

## Architecture

The project is composed of the following modules:

*   **eureka-server**: The Service Discovery Server where all microservices register.
*   **service-client**: A microservice responsible for managing `Client` entities.
    *   Finds, saves, and retrieves clients.
    *   Connected to a MySQL database (`clientservicedb`).
*   **service-car**: A microservice responsible for managing `Car` entities.
    *   Finds, saves, and retrieves cars.
    *   Uses `WebClient` to communicate with `service-client` to fetch client details associated with cars.
    *   Connected to a MySQL database (`carservicedb`).

## Technologies Used

*   **Java 17+** (Recommended)
*   **Spring Boot**
*   **Spring Cloud** (Eureka, OpenFeign/WebClient)
*   **Spring Data JPA**
*   **MySQL**
*   **Docker & Docker Compose**
*   **Maven**

## Prerequisites

*   JDK 17 or higher installed.
*   Maven installed.
*   Docker and Docker Compose installed (for databases).

## Getting Started

### 1. Start Databases

Use Docker Compose to start the MySQL databases for both services.

```bash
docker-compose up -d
```

This will start:
*   `mysql-client-service` on port `3306` (Database: `clientservicedb`)
*   `mysql-voiture-service` on port `3307` (Database: `carservicedb`)

### 2. Start Eureka Server

Navigate to the `eureka-server` directory and run:

```bash
cd eureka-server
mvn spring-boot:run
```

Access the Eureka Dashboard at: [http://localhost:8761](http://localhost:8761)

### 3. Start Service Client

Navigate to the `service-client` directory and run:

```bash
cd service-client
mvn spring-boot:run
```

This service will register itself with Eureka.

### 4. Start Service Car

Navigate to the `service-car` directory and run:

```bash
cd service-car
mvn spring-boot:run
```

This service will also register with Eureka and can now communicate with `service-client`.

## API Endpoints

### Service Client (Port 8081 - Default)

*   `GET /api/clients`: List all clients.
*   `GET /api/clients/{id}`: Get a client by ID.
*   `POST /api/clients`: Create a new client.

### Service Car (Port 8082 - Default)

*   `GET /api/cars`: List all cars (enriched with Client data).
*   `GET /api/cars/byClient/{clientId}`: List cars belonging to a specific client.
*   `POST /api/cars`: Create a new car.
*   `GET /api/test/client/{id}`: Test endpoint to fetch a client directly via `WebClient`.

## Configuration

*   **Database Configuration**:
    *   `service-client` connects to `jdbc:mysql://localhost:3306/clientservicedb`
    *   `service-car` connects to `jdbc:mysql://localhost:3307/carservicedb`
    *   Ensure credentials in `application.properties` (or `yml`) match those in `docker-compose.yml` (default `root`/`root`).

## Author

*   Youssef AIT SAID
