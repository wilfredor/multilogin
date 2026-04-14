# MultiLogin

A multi-database login system template built with Java, Spring MVC, and Maven. Designed to authenticate users against multiple SQL Server database instances from a single application — each database representing a different environment or tenant (e.g., different city branches).

## Features

- **Multi-database support** — Switch between multiple SQL Server databases at login time (e.g., LosAngeles, NewYork, Chicago, Houston)
- **Spring MVC architecture** — Controller-based routing with JSP views
- **Session management** — Server-side session with JSON serialization for client-side access via `/getSession` endpoint
- **Password encoding** — Base64-encoded credentials (`username:password`)
- **SQL injection protection** — Input escaping through a `StringHelper` utility
- **Stored procedure execution** — Generic stored procedure caller that forwards HTTP request parameters as SQL parameters

## Architecture

```
src/
├── main/
│   ├── java/br/com/multi/web/
│   │   ├── login/
│   │   │   ├── HomeController.java       # Landing page and session check
│   │   │   ├── LoginController.java      # Auth logic, DB selection, routing
│   │   │   ├── JdbcLoginDAO.java         # Database access layer
│   │   │   ├── LoginDAO.java             # DAO interface
│   │   │   └── SessionJson.java          # Session-to-JSON converter
│   │   └── utils/
│   │       ├── Encript.java              # SHA-256 hashing
│   │       ├── StringHelper.java         # SQL escape utility
│   │       ├── Labels.java               # UI/log constants
│   │       └── MvcConfiguration.java     # Spring MVC config
│   ├── resources/
│   │   ├── database/
│   │   │   ├── LosAngeles-Datasource.xml # DB connection configs
│   │   │   ├── NewYork-Datasource.xml
│   │   │   ├── Chicago-Datasource.xml
│   │   │   └── Houston-Datasource.xml
│   │   └── Spring-Module.xml             # Spring bean definitions
│   └── webapp/WEB-INF/
│       ├── views/                        # JSP templates
│       └── web.xml                       # Servlet configuration
└── pom.xml
```

## How It Works

1. User selects a **database** (city) from the login form
2. The app loads the corresponding Spring datasource bean
3. Credentials are validated against the selected database's `Users` stored procedure
4. On success, user attributes are stored in the HTTP session
5. Session data is accessible as JSON via the `/getSession` REST endpoint

## Requirements

- **Java** 1.6+
- **Maven** 3.x
- **SQL Server** with JTDS driver
- **Servlet container** (Tomcat, Jetty, etc.)

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/wilfredor/multilogin.git
   ```
2. Configure your database connections in `src/main/resources/database/*.xml`
3. Build with Maven:
   ```bash
   mvn clean package
   ```
4. Deploy the generated `web.war` to your servlet container

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Landing/login page |
| POST | `/login` | Authenticate (params: `database`, `username`, `password`) |
| GET | `/getSession` | Returns current session as JSON |
| GET | `/logout` | Invalidates session and redirects to login |
| GET | `/{name}` | Loads a named JSP view (requires active session) |

## Tech Stack

- **Java 1.6** + **Spring MVC 3.1**
- **Maven** for build and dependency management
- **JTDS** SQL Server JDBC driver
- **Gson / JSON-simple** for JSON handling
- **JSP** for server-side views
- **Log4j** for logging

## Author

Wilfredo Rodríguez

## License

This project is open source.
