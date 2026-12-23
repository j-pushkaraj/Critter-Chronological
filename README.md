<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:14532d,50:16a34a,100:2dd4bf&height=210&section=header&text=Critter%20Chronologer&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Enterprise%20Pet%20Care%20and%20Smart%20Scheduling%20SaaS%20Backend&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="Critter Chronologer Banner" />
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=4ADE80&center=true&vCenter=true&width=760&height=34&lines=Java+21+and+Spring+Boot+3.3+Enterprise+SaaS+Backend;Hibernate+JPA+Persistence+with+MySQL+8+and+DTO+Isolation;Skill-and-Availability+Staff+Routing+Verified+via+Postman" alt="Animated Highlights" />
  </p>


  <br/>

  <!-- Tech Stack Badges -->
  <a href="https://openjdk.org/"><img src="https://img.shields.io/badge/Java-21+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21+" /></a>
  <a href="https://spring.io/projects/spring-boot"><img src="https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.3.5" /></a>
  <a href="https://hibernate.org/"><img src="https://img.shields.io/badge/Spring_Data_JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white" alt="Spring Data JPA" /></a>
  <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL 8.0+" /></a>
  <a href="https://maven.apache.org/"><img src="https://img.shields.io/badge/Apache_Maven-3.9+-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" /></a>
  <a href="https://www.postman.com/"><img src="https://img.shields.io/badge/Postman-Collection-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" /></a>

  <br/>

  <!-- GitHub Dynamic Badges -->
  <a href="https://github.com/j-pushkaraj/Critter-Chronological/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/Critter-Chronological?style=for-the-badge&color=16a34a&logo=github" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/Critter-Chronological/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/Critter-Chronological?style=for-the-badge&color=0d9488&logo=github" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/Critter-Chronological?style=for-the-badge&color=14532d&logo=files&logoColor=white" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/Critter-Chronological?style=for-the-badge&color=2dd4bf&logo=git&logoColor=white" alt="Last Commit" />

  <br/><br/>

  <p>
    <a href="#overview"><b>Overview</b></a> •
    <a href="#features"><b>Features</b></a> •
    <a href="#architecture"><b>Architecture & ERD</b></a> •
    <a href="#screenshots"><b>Screenshots</b></a> •
    <a href="#api-reference"><b>API Reference</b></a> •
    <a href="#tech-stack"><b>Tech Stack</b></a> •
    <a href="#getting-started"><b>Getting Started</b></a> •
    <a href="#structure"><b>Structure</b></a>
  </p>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="overview"></a>
## 🌟 Executive Overview

**Critter Chronologer** is a production-grade **Spring Boot 3.3.5 / Java 21** Software-as-a-Service (SaaS) REST backend built for animal daycares, veterinary practices, and pet boarding facilities. It models complex relational workflows across **Customers**, **Pets**, **Employees**, and **Multi-Entity Service Schedules** using Spring Data JPA, Hibernate ORM, and MySQL 8.

The architecture strictly decouples the HTTP transport layer from JPA persistence entities via dedicated **Data Transfer Objects (DTOs)**, preventing circular JSON serialization while maintaining full transactional integrity (`@Transactional`) across multi-table operations. An isolated **H2 in-memory** profile powers 9 automated functional tests, complemented by an end-to-end Postman integration collection.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="features"></a>
## ✨ Key Features Matrix

| Domain | Capability | Implementation Highlights |
| :--- | :--- | :--- |
| 🐾 **Pet Registry** | Full Pet Lifecycle & Ownership | Supports `CAT`, `DOG`, `LIZARD`, `BIRD`, `FISH`, `SNAKE`, and `OTHER` types with birthdates, care notes, and automatic owner linkage |
| 👤 **Customer Portal** | Owner Profiles & Reverse Lookups | Manages customer contact rosters, associates multiple pets per owner, and resolves owners directly via `/user/customer/pet/{petId}` |
| 🧑‍⚕️ **Staff Competency** | Skills & Weekly Availability | Tracks employee competencies (`PETTING`, `WALKING`, `FEEDING`, `MEDICATING`, `SHAVING`) and `DayOfWeek` availability sets |
| 🧠 **Smart Matching Engine** | Skill + Date Staff Discovery | Filters staff by both requested calendar date (`DayOfWeek`) and full satisfaction of all required `EmployeeSkill` capabilities |
| 📅 **Multi-Entity Scheduling** | Flexible Appointment Orchestration | Coordinates many-to-many schedules across multiple pets, multiple staff members, and activity sets with queries by Pet, Employee, or Customer |
| 🛡️ **Clean Layered Design** | DTO Isolation & `@Transactional` | Controllers convert entities to lightweight DTOs; service boundaries ensure atomic persistence across MySQL and H2 test databases |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="architecture"></a>
## 🏗️ System Architecture & Entity-Relationship Model

### Layered Spring Boot Request Pipeline

```mermaid
flowchart LR
    Client["REST Client / Postman"] --> Ctrl["Controllers (/user, /pet, /schedule)"]
    Ctrl --> DTO["DTO Mappers (Entity <-> DTO)"]
    DTO --> Svc["@Transactional Services"]
    Svc --> Repo["Spring Data JPA Repositories"]
    Repo --> ORM["Hibernate ORM + HikariCP"]
    ORM --> MySQL[("MySQL 8.0 - Port 3306")]
    ORM -. "Test Profile" .-> H2[("H2 In-Memory DB")]

    style Client fill:#14532d,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
    style Ctrl fill:#166534,stroke:#4ade80,stroke-width:2px,color:#ffffff
    style DTO fill:#15803d,stroke:#86efac,stroke-width:2px,color:#ffffff
    style Svc fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
    style Repo fill:#0d9488,stroke:#5eead4,stroke-width:2px,color:#ffffff
    style ORM fill:#115e59,stroke:#99f6e4,stroke-width:2px,color:#ffffff
    style MySQL fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#ffffff
    style H2 fill:#1e293b,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
```

### Relational Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    CUSTOMERS ||--o{ PETS : "owns (1:N)"
    SCHEDULES }o--o{ PETS : "schedules_pets (M:N)"
    SCHEDULES }o--o{ EMPLOYEES : "schedules_employees (M:N)"
    SCHEDULES ||--o{ SCHEDULE_ACTIVITIES : "activities"
    EMPLOYEES ||--o{ EMPLOYEE_DAYS_AVAILABLE : "days_available"
    EMPLOYEES ||--o{ EMPLOYEE_SKILLS : "employee_skills"

    CUSTOMERS {
        bigint customer_id PK
        varchar customer_name
        varchar phone_number
        varchar customer_note
    }

    PETS {
        bigint pet_id PK
        varchar pet_name
        varchar pet_type
        date pet_dob
        varchar pet_note
        bigint customer_id FK
    }

    EMPLOYEES {
        bigint employee_id PK
        varchar employee_name
    }

    EMPLOYEE_DAYS_AVAILABLE {
        bigint employee_employee_id FK
        varchar days_available
    }

    EMPLOYEE_SKILLS {
        bigint employee_employee_id FK
        varchar employee_skills
    }

    SCHEDULES {
        bigint schedule_id PK
        date schedule_date
    }

    SCHEDULE_ACTIVITIES {
        bigint schedule_schedule_id FK
        varchar activities
    }
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="screenshots"></a>
## 📸 Visual Showcase & Verification Proofs

All live execution proofs, test results, and the reverse-engineered database ERD are archived in [`Output & ER Diagram/`](Output%20%26%20ER%20Diagram/).

| Database Entity-Relationship Diagram (ERD) | Functional Test Suite (9/9 Passing) |
| :---: | :---: |
| <img src="Output%20%26%20ER%20Diagram/Screenshot%202026-07-07%20at%202.42.15%E2%80%AFPM.png" alt="Database ER Diagram" width="460" /> | <img src="Output%20%26%20ER%20Diagram/Screenshot%202026-07-07%20at%202.44.47%E2%80%AFPM.png" alt="IntelliJ Functional Tests Passed" width="460" /> |
| *Generated relational schema with foreign keys & join tables* | *All 9 `CritterFunctionalTest` cases passing in IntelliJ IDEA* |

| Postman Collection Runner (All 200 OK) | Spring Boot Startup & HikariCP Pool |
| :---: | :---: |
| <img src="Output%20%26%20ER%20Diagram/Screenshot%202026-07-07%20at%202.44.09%E2%80%AFPM.png" alt="Postman Collection Test Results" width="460" /> | <img src="Output%20%26%20ER%20Diagram/Screenshot%202026-07-07%20at%202.40.08%E2%80%AFPM.png" alt="Spring Boot Server Launch" width="460" /> |
| *End-to-end Postman suite validating every REST endpoint* | *Embedded Tomcat running on port `8082` connected to MySQL* |

<details>
<summary><b>🔍 View Additional Build Proof — Maven Spring Boot Build Success</b></summary>
<br/>
<div align="center">
  <img src="Output%20%26%20ER%20Diagram/Screenshot%202026-07-07%20at%202.49.16%E2%80%AFPM.png" alt="Maven Build Success" width="850" />
  <br/>
  <em>Clean Maven lifecycle execution with <code>BUILD SUCCESS</code> and <code>EmployeeService</code> availability matching logic.</em>
</div>
</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="api-reference"></a>
## 📡 REST API Reference

**Base URL:** `http://localhost:8082`

| Domain | Method | Endpoint | Purpose |
| :--- | :---: | :--- | :--- |
| **Health** | `GET` | `/test` | Verify Spring Boot startup (`Critter Starter installed successfully`) |
| **Customer** | `POST` | `/user/customer` | Register a new pet owner and return `CustomerDTO` |
| **Customer** | `GET` | `/user/customer` | List all customers along with their owned `petIds` |
| **Customer** | `GET` | `/user/customer/pet/{petId}` | Look up the owner of a specific pet by `petId` |
| **Employee** | `POST` | `/user/employee` | Create a new employee with skills and optional availability |
| **Employee** | `POST` | `/user/employee/{employeeId}` | Retrieve an employee profile by `employeeId` |
| **Employee** | `PUT` | `/user/employee/{employeeId}` | Update an employee's `Set<DayOfWeek>` availability |
| **Employee** | `GET` | `/user/employee/availability` | Match employees available on requested date with all required skills |
| **Pet** | `POST` | `/pet` | Persist a new pet and bind it to its `ownerId` |
| **Pet** | `GET` | `/pet/{petId}` | Fetch a single pet record by `petId` |
| **Pet** | `GET` | `/pet` | Retrieve all registered pets |
| **Pet** | `GET` | `/pet/owner/{ownerId}` | Retrieve all pets belonging to a customer |
| **Schedule** | `POST` | `/schedule` | Schedule pets, employees, and activities on a target date |
| **Schedule** | `GET` | `/schedule` | List all schedules |
| **Schedule** | `GET` | `/schedule/pet/{petId}` | Fetch all schedules associated with a specific pet |
| **Schedule** | `GET` | `/schedule/employee/{employeeId}` | Fetch all schedules assigned to a specific employee |
| **Schedule** | `GET` | `/schedule/customer/{customerId}` | Fetch all schedules across every pet owned by a customer |

### Automated Functional Test Suite (`CritterFunctionalTest`)

| # | Test Case | Validated Behavior |
| :---: | :--- | :--- |
| 1 | `testCreateCustomer` | Customer persistence and auto-generated primary key |
| 2 | `testCreateEmployee` | Employee creation with `EmployeeSkill` element collection |
| 3 | `testAddPetsToCustomer` | Pet persistence and bidirectional customer ownership linkage |
| 4 | `testFindPetsByOwner` | Querying all pets belonging to a given `ownerId` |
| 5 | `testFindOwnerByPet` | Reverse lookup of `Customer` via owned `Pet` |
| 6 | `testChangeEmployeeAvailability` | Updating and persisting `DayOfWeek` availability sets |
| 7 | `testFindEmployeesByServiceAndTime` | Filtering staff matching both requested date and complete skill set |
| 8 | `testSchedulePetsForServiceWithEmployee` | Creating many-to-many schedules across pets, employees, and skills |
| 9 | `testFindScheduleByEntities` | Retrieving schedules filtered by Pet, Employee, and Customer |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## 🛠️ Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Runtime** | ![Java 21](https://img.shields.io/badge/Java-21+-ED8B00?style=flat-square&logo=openjdk&logoColor=white) | Modern LTS JVM runtime and language features |
| **Framework** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white) | Embedded Tomcat web server, DI container, and REST MVC |
| **ORM & Data** | ![Hibernate](https://img.shields.io/badge/Spring_Data_JPA-Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white) | Entity mapping, `@ElementCollection`, join tables, and repositories |
| **Production DB** | ![MySQL](https://img.shields.io/badge/MySQL-Connector/J_9.4.0-4479A1?style=flat-square&logo=mysql&logoColor=white) | Persistent relational storage (`Critter_Chronologer_Exam`) |
| **Test DB** | ![H2](https://img.shields.io/badge/H2-In--Memory-1d4ed8?style=flat-square&logo=databricks&logoColor=white) | Zero-setup isolated relational database for JUnit tests |
| **Utilities** | ![Guava](https://img.shields.io/badge/Google_Guava-28.1--jre-4285F4?style=flat-square&logo=google&logoColor=white) | Collection utilities and helper constructs |
| **Build & Test** | ![Maven](https://img.shields.io/badge/Maven-JUnit_5-C71A36?style=flat-square&logo=apachemaven&logoColor=white) | Dependency resolution, compilation, and functional test runner |
| **API Verification** | ![Postman](https://img.shields.io/badge/Postman-Collection-FF6C37?style=flat-square&logo=postman&logoColor=white) | Automated endpoint integration suite (`Udacity.postman_collection.json`) |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## 🚀 Getting Started

### Prerequisites
- **Java JDK 21+**
- **Apache Maven 3.8+**
- **MySQL Server 8.0+** (for running the server locally; tests run standalone against H2)

### 1. Clone the Repository
```bash
git clone https://github.com/j-pushkaraj/Critter-Chronological.git
cd Critter-Chronological
```

### 2. Provision MySQL Schema & Configure Properties
Create the target database in MySQL:
```sql
CREATE DATABASE Critter_Chronologer_Exam;
```

Update your local credentials in `starter/critter/src/main/resources/application.properties`:
```properties
server.port=8082
spring.jpa.defer-datasource-initialization=true
spring.datasource.url=jdbc:mysql://localhost:3306/Critter_Chronologer_Exam
spring.datasource.username=root
spring.datasource.password=<YOUR_MYSQL_PASSWORD>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

### 3. Run Automated Functional Tests (H2 In-Memory)
```bash
cd starter/critter
mvn clean test
```

### 4. Build & Launch the Application
```bash
cd starter/critter
mvn clean spring-boot:run
```

Verify the server is live on port `8082`:
```bash
curl http://localhost:8082/test
# Output: Critter Starter installed successfully
```

### 5. Run the Postman Collection
Import `starter/critter/src/main/resources/Udacity.postman_collection.json` into Postman and run the collection against `http://localhost:8082`.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="structure"></a>
## 📂 Project Structure

```text
Critter-Chronological/
├── Output & ER Diagram/                                  # Verified ERD, test runs, Postman & build proofs
│   ├── Screenshot 2026-07-07 at 2.40.08 PM.png           # Spring Boot startup & HikariCP pool
│   ├── Screenshot 2026-07-07 at 2.42.15 PM.png           # Database ER Diagram
│   ├── Screenshot 2026-07-07 at 2.44.09 PM.png           # Postman collection runner (200 OK)
│   ├── Screenshot 2026-07-07 at 2.44.47 PM.png           # 9/9 IntelliJ functional tests passing
│   └── Screenshot 2026-07-07 at 2.49.16 PM.png           # Maven BUILD SUCCESS
├── starter/
│   ├── README.md
│   └── critter/
│       ├── pom.xml                                       # Spring Boot 3.3.5 / Java 21 Maven POM
│       └── src/
│           ├── main/
│           │   ├── java/com/udacity/jdnd/course3/critter/
│           │   │   ├── CritterApplication.java           # Spring Boot entry point
│           │   │   ├── CritterController.java            # Health endpoint (/test)
│           │   │   ├── pet/                              # Pet entity, DTO, PetType, Repository, Service, Controller
│           │   │   ├── schedule/                         # Schedule entity, DTO, Repository, Service, Controller
│           │   │   └── user/                             # Customer & Employee entities, DTOs, Skills, Repos, Services, UserController
│           │   └── resources/
│           │       ├── application.properties            # MySQL datasource & port 8082 config
│           │       └── Udacity.postman_collection.json   # End-to-end Postman test collection
│           └── test/
│               ├── java/com/udacity/jdnd/course3/critter/
│               │   └── CritterFunctionalTest.java        # 9 automated JUnit 5 functional tests
│               └── resources/
│                   └── application.properties            # H2 in-memory test profile
└── README.md
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

## 👤 Author & License

<div align="center">

Crafted with ❤️ by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)**

[![GitHub Profile](https://img.shields.io/badge/GitHub-j--pushkaraj-14532d?style=for-the-badge&logo=github&logoColor=white)](https://github.com/j-pushkaraj)

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14532d,50:16a34a,100:2dd4bf&height=110&section=footer" width="100%" alt="Footer Wave" />
</div>
