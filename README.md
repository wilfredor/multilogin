# MultiLogin

Multi-database login system. Java + Spring MVC + Maven. Authenticates against multiple SQL Server instances, each representing a different tenant/environment.

## How it works

1. User selects database (city) from login form
2. App loads corresponding Spring datasource bean
3. Credentials validated via stored procedure on selected DB
4. Session stored server-side, accessible as JSON via `/getSession`

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Login page |
| POST | `/login` | Authenticate (params: `database`, `username`, `password`) |
| GET | `/getSession` | Current session as JSON |
| GET | `/logout` | Invalidate session, redirect to login |
| GET | `/{name}` | Load named JSP view (requires session) |

## Structure

```
src/main/java/br/com/multi/web/
├── login/
│   ├── HomeController.java       # Landing page, session check
│   ├── LoginController.java      # Auth logic, DB selection
│   ├── JdbcLoginDAO.java         # Database access
│   ├── LoginDAO.java             # DAO interface
│   └── SessionJson.java          # Session-to-JSON converter
└── utils/
    ├── Encript.java              # SHA-256 hashing
    ├── StringHelper.java         # SQL escape utility
    ├── Labels.java               # Constants
    └── MvcConfiguration.java     # Spring MVC config

src/main/resources/database/
├── LosAngeles-Datasource.xml
├── NewYork-Datasource.xml
├── Chicago-Datasource.xml
└── Houston-Datasource.xml
```

## Requirements

- Java 1.6+
- Maven 3.x
- SQL Server (JTDS driver)
- Servlet container (Tomcat, Jetty)

## Build

```bash
git clone https://github.com/wilfredor/multilogin.git
cd multilogin
mvn clean package
```

Configure DB connections in `src/main/resources/database/*.xml`. Deploy `web.war` to servlet container.

## Stack

Java 1.6, Spring MVC 3.1, JTDS, Gson, JSP, Log4j.
