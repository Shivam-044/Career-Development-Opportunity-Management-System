# CareerForge
### Career Development & Opportunity Management System

**A Java desktop application for organising skills, opportunities, applications, and interview preparation in one place.**

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk" alt="Java 21">
  <img src="https://img.shields.io/badge/JavaFX-21-blue?style=for-the-badge" alt="JavaFX 21">
  <img src="https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL 8">
  <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven" alt="Maven">
  <img src="https://img.shields.io/badge/JUnit-5-green?style=for-the-badge&logo=junit5" alt="JUnit 5">
</p>

<p align="center">
  <a href="https://github.com/Shivam-044/Career-Development-Opportunity-Management-System"><strong>View Repository</strong></a>
</p>

---

## Overview

CareerForge is a JavaFX desktop application for managing the practical parts of a placement-preparation workflow. It brings student details, technical skills, company records, opportunities, applications, and interview rounds into one workspace.

The application uses Java 21, JavaFX, JDBC, and MySQL. Its layered design separates the interface, business services, data-access interfaces, and JDBC persistence.

> **Scope:** CareerForge is an information-management tool. It does not scrape job portals, automatically submit applications, or contact recruiters.

## Screenshots

The repository includes screenshots of the main application areas.

| Dashboard | Profile |
|---|---|
| ![CareerForge dashboard](career-development-opportunity-management-system/docs/screenshots/Dashboard.png.png) | ![Student profile](career-development-opportunity-management-system/docs/screenshots/My%20Profile.png.png) |

| Skills | Opportunities |
|---|---|
| ![Skills](career-development-opportunity-management-system/docs/screenshots/Skills.png.png) | ![Opportunities](career-development-opportunity-management-system/docs/screenshots/Opportunities.png.png) |

| Applications | Interviews |
|---|---|
| ![Applications](career-development-opportunity-management-system/docs/screenshots/Application.png.png) | ![Interviews](career-development-opportunity-management-system/docs/screenshots/Interviews.png.png) |

| Companies | Reports |
|---|---|
| ![Companies](career-development-opportunity-management-system/docs/screenshots/Companies.png.png) | ![Reports](career-development-opportunity-management-system/docs/screenshots/Reports.png.png) |

## Key Features

| Feature | Description |
|---|---|
| Student profile | Maintain academic and personal details with validation. |
| Skill tracker | Record technical skills, proficiency, and learning status. |
| Company management | Maintain a structured list of target companies. |
| Opportunity management | Track roles, eligibility, required skills, source links, and deadlines. |
| Application tracker | Manage applications through a controlled status workflow with duplicate protection. |
| Interview management | Record interview rounds, schedules, modes, outcomes, and feedback. |
| Dashboard | Review application statistics, skill progress, upcoming interviews, and approaching deadlines. |
| Reminders | Surface interviews and deadlines occurring within the next seven days. |
| Themes | Switch between light and dark themes with remembered preferences. |
| Search and filters | Find and organise records across supported pages. |
| Reports and CSV export | Visualise application/interview information and export records. |
| Accessibility | Enable reduced motion to disable page transitions and animated counters. |

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Desktop UI | JavaFX 21, FXML, CSS |
| Database | MySQL 8.0.16+ |
| Connectivity | JDBC, MySQL Connector/J |
| Build | Maven |
| Tests | JUnit 5 |

## Architecture

```text
JavaFX (FXML + CSS)
        |
        v
FX Controllers
        |
        v
Services (business rules)
        |
        v
DAO interfaces
        |
        v
JDBC implementations
        |
        v
MySQL
```

The JavaFX layer uses `FxTaskRunner` to execute service/database work off the JavaFX Application Thread and apply results back on the UI thread.

See [the JavaFX migration notes](career-development-opportunity-management-system/docs/javafx-migration.md), [database documentation](career-development-opportunity-management-system/database/README.md), and the `docs` directory for more detail.

## Getting Started

### Prerequisites

- JDK 21
- Maven 3.9+
- MySQL Server 8.0.16+

Verify the tools:

```powershell
java -version
mvn -v
```

### 1. Clone and enter the Maven project

```bash
git clone https://github.com/Shivam-044/Career-Development-Opportunity-Management-System.git
cd Career-Development-Opportunity-Management-System/career-development-opportunity-management-system
```

**Important:** The Maven `pom.xml`, `src`, `database`, and `config` directories are inside `career-development-opportunity-management-system`. Run the following Maven commands from that directory, not from the repository root.

### 2. Create the database

Use MySQL Workbench or another MySQL client to run the scripts from the nested project directory:

1. `database/schema.sql` — creates the database and tables.
2. `database/setup-user.sql` — creates the restricted application user. Replace the example `CHANGE_ME` password before running it.
3. `database/sample-data.sql` — optional synthetic demo records.

The application uses the `tracker_app` account rather than the MySQL `root` account.

### 3. Configure database access

Copy `config/application.properties.example` to `config/application.properties` and set your local database credentials. The real credentials file is ignored by Git.

Alternatively, set environment variables in PowerShell:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/student_placement_tracker"
$env:DB_USER = "tracker_app"
$env:DB_PASSWORD = "your-password"
```

### 4. Compile and run

From `career-development-opportunity-management-system/`:

```bash
mvn clean test
mvn javafx:run
```

### 5. Package

```bash
mvn clean package
```

The generated JAR and Windows packaging scripts are documented in the nested project directory. JavaFX packaging is platform-sensitive; build on the operating system where the application will run.

## Application status workflow

Applications follow controlled transitions:

```text
Applied -> Assessment -> Interview -> Offer
    \           \             \-> Rejected
     \           \--------------> Withdrawn
      \--------------------------> Rejected / Withdrawn
```

Offer, Rejected, and Withdrawn are final states in the normal workflow. The application also provides a deliberate correction action for accidental status changes.

## Testing

The project uses JUnit 5. Run the test suite from the nested Maven project directory:

```bash
mvn test
```

The JavaFX migration notes describe the checks performed during development and identify runtime verification that still needs to be performed against the real JavaFX artifacts.

## Project structure

```text
career-development-opportunity-management-system/
├── database/       # Schema, setup-user, and optional sample data
├── docs/           # Architecture, migration notes, and screenshots
├── config/         # Example application configuration
├── scripts/        # Windows packaging helpers
├── src/
│   ├── main/       # Java source and JavaFX resources
│   └── test/       # JUnit tests
└── pom.xml         # Maven build
```

## Limitations

- A local MySQL server and valid application credentials are required.
- The JAR is not a self-contained database distribution.
- The JavaFX UI must be run in a graphical desktop environment.
- No automatic job-portal scraping or application submission is provided.
