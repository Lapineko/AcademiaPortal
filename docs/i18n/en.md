# AcademiaPortal

A portal website system for academic departments, used to publish news and announcements, manage carousel images and attachments, and distinguish front-end readers from back-end administrators through role-based access control.

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## Overview

AcademiaPortal is a college portal website built on Java EE (Servlet / JSP / JSTL). The front end serves students, faculty, and the public, organizing news content into sections such as college introduction, faculty, and academic notices, with a carousel on the home page. The back end (the APMS administration system) gives administrators visual tools to maintain news, carousel images, and attachments. Users sign in with an account, and the system controls access to the back end and to specific news content based on roles (student, teacher, administrator, etc.).

## Key Features

- **News publishing and management**: create, edit, delete, and publish news articles, with section categorization, pinning, and view counters.
- **Carousel management**: maintain home page carousel images, titles, and ordering; activate or deactivate entries.
- **Attachment management**: upload and manage attachments for news articles. The per-file size limit is set in the deployment descriptor (10 MB by default).
- **Role-based access control**: login authentication and session management; back-end pages are open only to the `admin` / `adminteacher` roles.
- **News view permissions**: filter front-end content according to each article's view permission and the user's role.
- **Responsive front-end pages**: HTML / CSS / JavaScript pages that adapt to different devices.

## Technology Stack

| Category | Technology |
| --- | --- |
| Back end | Java EE (Servlet 4.0, JSP, JSTL 1.2) |
| Front end | HTML, CSS, JavaScript |
| Database | MySQL (mysql-connector-java 8.0.27) |
| Build | Maven 3.8.5 (Maven Wrapper included), packaged as a WAR |
| Runtime | JDK 8, a Servlet container compatible with the `javax.servlet` namespace (e.g. Tomcat 9) |

## Getting Started

### Prerequisites

- JDK 8 or later
- MySQL 5.7 / 8.0
- A Servlet container (e.g. Apache Tomcat 9)
- Maven 3.8+ (or use the included `mvnw` / `mvnw.cmd`; no separate installation required)

### 1. Clone the repository

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. Initialize the database

Create the database and import the initialization scripts provided by the project:

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`: creates the news table (`news`), the news attachment table (`NewsAttachment`), and the carousel table (`Carousel`).
- `src/main/2.sql`: creates the user table (`Users`) and inserts sample account data.

### 3. Configure the database connection

Database connection parameters live in `src/main/java/com/academiaportal/util/SQLHelper.java`:

- By default it connects to `jdbc:mysql://localhost:3306/academiaportal` with user `root`.
- The password is read from the `DB_PASSWORD` environment variable first; if unset, the placeholder value in the code is used. Adjust the `URL`, `USERNAME`, and `PASSWORD` constants in that class for your environment.

### 4. Build the project

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

Per the `pom.xml` configuration, the intended artifact is `target/AcademiaPortal-1.0-SNAPSHOT.war`; however, due to the known issue described below, running the build as-is currently does not produce this WAR.

### 5. Deploy and access

Deploy the generated WAR file to a Servlet container (for example, the `webapps` directory of Tomcat) and start the container. The URLs below assume a deployment context path of `/AcademiaPortal` (the actual path depends on the deployment name in your container):

- Front-end home: `http://localhost:8080/AcademiaPortal/index.jsp`
- Login page: `http://localhost:8080/AcademiaPortal/login.jsp`
- Back-end administration: `http://localhost:8080/AcademiaPortal/APMS/admin.jsp` (requires the `admin` or `adminteacher` role)

During development you can also run the application directly from your IDE using a `war_exploded` deployment.

## Usage

### Front-end pages

| Page | Description |
| --- | --- |
| `index.jsp` | Home page with the carousel and entry points to each news section |
| `newsList.jsp?type=...` | Browse the news list by section (e.g. `collegeIntro`, `academicNotice`) |
| `news.jsp` | News detail page showing the body and attachments |
| `login.jsp` | User login |

Some articles have view permissions set; access by anonymous users or mismatched roles is blocked by `NewsPermissionFilter`.

### Back-end administration (APMS)

Sign in with an account whose role in the `Users` table is `admin` or `adminteacher`, then open `/APMS/admin.jsp` to maintain:

- **News management**: publish, edit, and delete articles; configure pinning and view permissions.
- **Carousel management**: upload, order, activate, or deactivate home page carousel images.

The sample accounts in `src/main/2.sql` are meant only for trying out the application; replace them with your own account data before deployment.

## Configuration

| Item | Location | Notes |
| --- | --- | --- |
| Database connection | `src/main/java/com/academiaportal/util/SQLHelper.java` | Edit the `URL`, `USERNAME`, and `PASSWORD` constants; the password can be supplied via the `DB_PASSWORD` environment variable |
| Upload size limits | `src/main/webapp/WEB-INF/web.xml` | `multipart-config` of each Servlet (10 MB per file by default) |
| Page encoding | `src/main/webapp/WEB-INF/web.xml` | JSP pages use UTF-8 throughout |

## Project Structure

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # Data access layer (UserDAO, NewsDAO, CarouselDAO, NewsAttachmentDAO)
│   ├── entity/     # Entity classes (User, News, Carousel, NewsAttachment)
│   ├── filter/     # Filters (APMS login auth, news view permission)
│   ├── servlet/    # Controllers (Login, News, Carousel, NewsAttachment)
│   └── util/       # SQLHelper database utility
├── src/main/webapp/
│   ├── APMS/       # Back-end administration pages
│   ├── editer/     # Editor front-end resources (JS/CSS)
│   ├── styles/     # Front-end styles
│   ├── images/     # Site images
│   ├── error.jsp   # Error page
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # Carousel table script
│   └── news.sql     # News table script
├── src/main/1.sql  # News, attachment, and carousel table schemas
├── src/main/2.sql  # User table and sample accounts
├── pom.xml         # Maven build configuration
└── mvnw / mvnw.cmd # Maven Wrapper scripts
```

## Known Issue (Build)

- All 15 Java source files in this repository (under `src/main/java/`) currently begin with a UTF-8 BOM (`\ufeff`). Running `./mvnw clean package` as shown above fails at the compile phase with the javac error `illegal character: '\ufeff'`, and **no WAR is produced**.
- Suggested troubleshooting: re-save the Java source files as UTF-8 without BOM, then run the build again.
- Not yet verified in practice: the project build and WAR generation, the database connection, and page access after deployment. The relevant steps in this document have not been confirmed in a real environment; please rely on the test results in your own environment.

## Contributing

Issues and Pull Requests are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open-sourced under the [Apache License 2.0](../../LICENSE). See the [LICENSE](../../LICENSE) and [NOTICE](../../NOTICE) files for details.
