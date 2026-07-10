# 🚖 RideVault – Java Backend Application

![Java](https://img.shields.io/badge/Java-17+-F89820?style=for-the-badge&logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-Database-blue?style=for-the-badge)
![OOP](https://img.shields.io/badge/Object--Oriented-Design-32CD32?style=for-the-badge)

RideVault is a **Java-based backend application** that simulates the core workflow of a modern ride-hailing platform. Built using **Java, JDBC, PostgreSQL, and Maven**, the project follows a clean **Model–Service–DAO architecture** and demonstrates core backend engineering concepts including **Object-Oriented Design, transaction management, concurrency control, secure database interactions, and geospatial fare computation**.

---

# 📖 Project Overview

RideVault demonstrates backend software engineering concepts by combining **Object-Oriented Design**, **JDBC**, and **PostgreSQL** within a layered **Model–Service–DAO architecture**.

The application supports the complete ride lifecycle—from rider registration and ride booking to driver assignment, fare computation, wallet settlement, and ride completion. Alongside functional capabilities, the project emphasizes engineering principles such as **transaction management**, **concurrency control**, **secure database interactions**, and **modular software design**.

The goal of the project is not only to implement ride-booking functionality but also to explore the design of reliable, maintainable, and modular backend software.

---

# ⭐ Engineering Highlights

- **Layered Architecture:** Designed using a clean **Model–Service–DAO** architecture to separate business logic, data access, and domain models.
- **ACID Transactions:** Ensured atomic financial operations using explicit transaction management and rollback mechanisms for wallet updates.
- **Concurrency Control:** Prevented inconsistent ride allocation using **optimistic locking** and conditional SQL updates during simultaneous ride acceptance.
- **Secure Database Access:** Eliminated SQL injection vulnerabilities by consistently using **PreparedStatement** across all DAO operations.
- **Geospatial Fare Computation:** Implemented ride fare estimation using the **Haversine formula** together with **O(1) bounding-box filtering** for efficient surge pricing.
- **Object-Oriented Design:** Applied inheritance, encapsulation, and modular design principles to build a maintainable backend application.

---

# 🏗️ System Architecture

RideVault follows a **layered Model–Service–DAO architecture**, ensuring a clear separation of concerns between user interaction, business logic, and data persistence. This modular design improves maintainability, testability, and extensibility by assigning each layer a well-defined responsibility.

```text
                    Console Interface
                           │
                           ▼
                   Service Layer
      (Business Logic & Workflow Management)
                           │
                           ▼
                     DAO Layer
        (JDBC-Based Database Operations)
                           │
                           ▼
                  PostgreSQL Database
```

## Layer Responsibilities

### Console Interface

- Provides a menu-driven command-line interface.
- Collects user input and delegates requests to the service layer.

### Service Layer

- Implements business logic including ride booking, fare computation, driver assignment, wallet settlement, and ride lifecycle management.
- Coordinates multiple DAO operations while enforcing business rules.

### DAO Layer

- Encapsulates all database interactions using JDBC.
- Executes SQL queries while isolating persistence logic from business logic.

### PostgreSQL Database

- Stores riders, drivers, vehicles, rides, wallets, fare rules, and related application data.

---

# 🚀 Backend Capabilities

## 👤 User Management

- Supports separate registration and authentication workflows for riders and drivers.
- Maintains user profiles, vehicle information, and account status.

## 🚖 Ride Lifecycle Management

- Handles the complete ride workflow from booking to completion.
- Assigns available drivers and manages ride status transitions.
- Maintains ride history for riders and drivers.

## 💰 Fare & Payment Processing

- Computes fares using distance-based pricing powered by the Haversine formula.
- Applies dynamic surge pricing based on ride demand.
- Automates fare settlement, including platform commission and driver payouts.

## 🔄 Concurrency Management

- Prevents conflicting ride assignments using optimistic locking.
- Ensures consistent ride state during simultaneous ride acceptance attempts.

## 🔒 Secure Data Access

- Uses `PreparedStatement` throughout the DAO layer to prevent SQL injection.
- Coordinates transaction-aware database operations through the service layer.

---

# ⚡ Key Engineering Decisions

### Layered Architecture

The application follows a **Model–Service–DAO** architecture to maintain a clear separation between business logic, data access, and domain models. This improves modularity, maintainability, and makes individual components easier to extend.

### Secure Database Interactions

All database operations use **PreparedStatement** to eliminate SQL injection vulnerabilities while providing a consistent interface for executing parameterized SQL queries.

### Transaction Management

Financial operations involving rider wallets, driver earnings, and platform commissions are executed within database transactions, ensuring atomic updates and preserving data consistency in the event of failures.

### Concurrency Control

Ride acceptance is protected using optimistic locking with conditional SQL updates, preventing conflicting state transitions when multiple drivers attempt to accept the same ride simultaneously.

### Modular Business Logic

Business rules such as ride booking, fare computation, wallet settlement, and driver assignment are implemented within the service layer, allowing the presentation layer to remain lightweight and focused on user interaction.

---

# 📂 Project Structure

```text
RideVault/
│
├── src/
│   ├── model/
│   │   ├── User.java
│   │   ├── Rider.java
│   │   ├── Driver.java
│   │   ├── Ride.java
│   │   └── Wallet.java
│   │
│   ├── dao/
│   │   ├── RiderDAO.java
│   │   ├── DriverDAO.java
│   │   ├── RideDAO.java
│   │   ├── WalletDAO.java
│   │   └── PricingDAO.java
│   │
│   ├── service/
│   │   ├── RiderService.java
│   │   ├── DriverService.java
│   │   └── RideService.java
│   │
│   ├── util/
│   │   └── DatabaseConnection.java
│   │
│   └── Main.java
│
├── Database/
├── pom.xml
└── README.md
```

## Directory Overview

| Directory | Description |
|------------|-------------|
| **model/** | Defines the core domain entities used throughout the application. |
| **dao/** | Encapsulates all JDBC interactions and SQL operations with PostgreSQL. |
| **service/** | Implements business logic including ride booking, fare computation, wallet settlement, and driver assignment. |
| **util/** | Contains utility classes such as database connection management. |
| **Database/** | Stores SQL scripts required for database initialization. |
| **Main.java** | Entry point providing the interactive console interface. |

---

# ▶️ Getting Started

## Prerequisites

- Java JDK 8 or later
- PostgreSQL (v12 or later)
- Apache Maven
- IntelliJ IDEA / VS Code / Eclipse
- pgAdmin (optional)

---

## Clone the Repository

```bash
git clone https://github.com/<username>/RideVault.git
cd RideVault
```

---

## Configure the Database

- Create a PostgreSQL database.
- Execute the SQL schema:

```text
Database/schema.sql
```

- Update your PostgreSQL credentials in:

```text
src/main/java/com/ridevault/util/DatabaseConnection.java
```

---

## Build the Project

```bash
mvn clean compile
```

---

## Run the Application

```bash
mvn exec:java -Dexec.mainClass="com.ridevault.Main"
```

The application will launch the RideVault console interface.

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| **Java** | Core application development |
| **JDBC** | Database connectivity |
| **PostgreSQL** | Relational database management |
| **Maven** | Dependency management and project build |
| **SQL** | Data querying and transaction management |
| **Object-Oriented Programming** | Modular software design |

---

# 🚀 Future Enhancements

- Migrate the backend to **Spring Boot** with RESTful APIs.
- Implement **JWT-based authentication and authorization**.
- Containerize the application using **Docker**.
- Integrate **Google Maps APIs** for real-time routing and navigation.
- Add **live driver tracking** using WebSockets.
- Introduce **ride ratings and reviews** for riders and drivers.
- Implement **Redis caching** to optimize frequently accessed data.
- Develop a web-based frontend for the backend services.
