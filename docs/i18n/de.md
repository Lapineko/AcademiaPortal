# AcademiaPortal

Ein Portalwebsystem für akademische Fachbereiche, mit dem Nachrichten veröffentlicht, Karussellbilder und Anhänge verwaltet und über rollenbasierte Zugriffskontrolle zwischen Frontend-Lesern und Backend-Administratoren unterschieden wird.

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## Überblick

AcademiaPortal ist ein Hochschulportal auf Basis von Java EE (Servlet / JSP / JSTL). Das Frontend richtet sich an Studierende, Lehrende und die Öffentlichkeit und zeigt Nachrichten nach Rubriken geordnet an – etwa zur Vorstellung des Fachbereichs, zum Lehrkörper und zu Mitteilungen aus dem Lehrbetrieb – mit einem Karussell auf der Startseite. Das Backend (das APMS-Verwaltungssystem) bietet Administratoren visuelle Werkzeuge zur Pflege von Nachrichten, Karussellbildern und Anhängen. Benutzer melden sich mit einem Konto an; das System steuert den Zugriff auf das Backend und auf bestimmte Nachrichteninhalte anhand der Rolle (Studierende, Lehrende, Administratoren usw.).

## Hauptfunktionen

- **Nachrichtenverwaltung**: Erstellen, Bearbeiten, Löschen und Veröffentlichen von Nachrichten, mit Rubriken, Anheften (Pinning) und Aufrufzähler.
- **Karussellverwaltung**: Pflege der Karussellbilder, Titel und Reihenfolge auf der Startseite; Einträge aktivieren oder deaktivieren.
- **Anhangsverwaltung**: Hochladen und Verwalten von Anhängen zu Nachrichten. Die maximale Dateigröße ist im Deployment-Deskriptor konfiguriert (standardmäßig 10 MB pro Datei).
- **Rollenbasierte Zugriffskontrolle**: Login-Authentifizierung und Sitzungsverwaltung; Backend-Seiten sind nur für die Rollen `admin` / `adminteacher` zugänglich.
- **Leserechte für Nachrichten**: Filterung der Frontend-Inhalte anhand der Leserechte jedes Artikels und der Benutzerrolle.
- **Responsive Frontend-Seiten**: HTML-/CSS-/JavaScript-Seiten, die sich an verschiedene Geräte anpassen.

## Technologie-Stack

| Kategorie | Technologie |
| --- | --- |
| Backend | Java EE (Servlet 4.0, JSP, JSTL 1.2) |
| Frontend | HTML, CSS, JavaScript |
| Datenbank | MySQL (mysql-connector-java 8.0.27) |
| Build | Maven 3.8.5 (Maven Wrapper enthalten), Packaging als WAR |
| Laufzeitumgebung | JDK 8, Servlet-Container kompatibel mit dem `javax.servlet`-Namespace (z. B. Tomcat 9) |

## Schnellstart

### Voraussetzungen

- JDK 8 oder höher
- MySQL 5.7 / 8.0
- Ein Servlet-Container (z. B. Apache Tomcat 9)
- Maven 3.8+ (oder die mitgelieferten Skripte `mvnw` / `mvnw.cmd` verwenden; keine separate Installation nötig)

### 1. Repository klonen

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. Datenbank initialisieren

Datenbank anlegen und die mitgelieferten Initialisierungsskripte importieren:

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`: erstellt die Nachrichtentabelle (`news`), die Anhangtabelle (`NewsAttachment`) und die Karusselltabelle (`Carousel`).
- `src/main/2.sql`: erstellt die Benutzertabelle (`Users`) und fügt Beispielkonten ein.

### 3. Datenbankverbindung konfigurieren

Die Verbindungsparameter liegen in `src/main/java/com/academiaportal/util/SQLHelper.java`:

- Standardmäßig wird `jdbc:mysql://localhost:3306/academiaportal` mit dem Benutzer `root` verwendet.
- Das Passwort wird zuerst aus der Umgebungsvariable `DB_PASSWORD` gelesen; ist sie nicht gesetzt, wird der Platzhalterwert im Code verwendet. Passen Sie die Konstanten `URL`, `USERNAME` und `PASSWORD` in dieser Klasse an Ihre Umgebung an.

### 4. Projekt bauen

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

Laut `pom.xml`-Konfiguration ist das Zielartefakt `target/AcademiaPortal-1.0-SNAPSHOT.war`; aufgrund des unten beschriebenen bekannten Problems wird bei einem direkten Build derzeit jedoch kein WAR erzeugt.

### 5. Deployment und Zugriff

Die erzeugte WAR-Datei in einen Servlet-Container deployen (z. B. in das `webapps`-Verzeichnis von Tomcat) und den Container starten. Die folgenden URLs setzen einen Kontextpfad von `/AcademiaPortal` beim Deployment voraus (der tatsächliche Pfad hängt vom Namen des Deployments im Container ab):

- Frontend-Startseite: `http://localhost:8080/AcademiaPortal/index.jsp`
- Login-Seite: `http://localhost:8080/AcademiaPortal/login.jsp`
- Backend-Verwaltung: `http://localhost:8080/AcademiaPortal/APMS/admin.jsp` (Rolle `admin` oder `adminteacher` erforderlich)

Während der Entwicklung kann die Anwendung auch direkt aus der IDE mit einem `war_exploded`-Deployment gestartet werden.

## Verwendung

### Frontend-Seiten

| Seite | Beschreibung |
| --- | --- |
| `index.jsp` | Startseite mit Karussell und Einstiegen zu den Nachrichtenrubriken |
| `newsList.jsp?type=...` | Nachrichtenliste nach Rubrik (z. B. `collegeIntro`, `academicNotice`) |
| `news.jsp` | Nachrichtendetailseite mit Text und Anhängen |
| `login.jsp` | Benutzer-Login |

Für einige Artikel sind Leserechte gesetzt; Zugriffe ohne Anmeldung oder mit abweichender Rolle werden durch `NewsPermissionFilter` blockiert.

### Backend-Verwaltung (APMS)

Melden Sie sich mit einem Konto an, dessen Rolle in der Tabelle `Users` `admin` oder `adminteacher` ist, und öffnen Sie `/APMS/admin.jsp`, um Folgendes zu pflegen:

- **Nachrichtenverwaltung**: Artikel veröffentlichen, bearbeiten, löschen; Anheften und Leserechte konfigurieren.
- **Karussellverwaltung**: Bilder der Startseite hochladen, ordnen, aktivieren oder deaktivieren.

Die Beispielkonten in `src/main/2.sql` dienen nur zum ersten Ausprobieren; ersetzen Sie sie vor dem Deployment durch eigene Kontodaten.

## Konfiguration

| Element | Ort | Hinweise |
| --- | --- | --- |
| Datenbankverbindung | `src/main/java/com/academiaportal/util/SQLHelper.java` | Konstanten `URL`, `USERNAME` und `PASSWORD` anpassen; das Passwort kann über die Umgebungsvariable `DB_PASSWORD` bereitgestellt werden |
| Upload-Größenlimits | `src/main/webapp/WEB-INF/web.xml` | `multipart-config` der einzelnen Servlets (standardmäßig 10 MB pro Datei) |
| Seitenkodierung | `src/main/webapp/WEB-INF/web.xml` | JSP-Seiten durchgehend in UTF-8 |

## Projektstruktur

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # Datenzugriffsschicht (UserDAO, NewsDAO, CarouselDAO, NewsAttachmentDAO)
│   ├── entity/     # Entitätsklassen (User, News, Carousel, NewsAttachment)
│   ├── filter/     # Filter (APMS-Login-Authentifizierung, Leserechte für Nachrichten)
│   ├── servlet/    # Controller (Login, News, Carousel, NewsAttachment)
│   └── util/       # Datenbank-Hilfsklasse SQLHelper
├── src/main/webapp/
│   ├── APMS/       # Backend-Verwaltungsseiten
│   ├── editer/     # Editor-Frontend-Ressourcen (JS/CSS)
│   ├── styles/     # Frontend-Styles
│   ├── images/     # Website-Bilder
│   ├── error.jsp   # Fehlerseite
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # Skript für die Carousel-Tabelle
│   └── news.sql     # Skript für die News-Tabelle
├── src/main/1.sql  # Schemas der Tabellen Nachrichten, Anhänge und Karussell
├── src/main/2.sql  # Benutzertabelle und Beispielkonten
├── pom.xml         # Maven-Build-Konfiguration
└── mvnw / mvnw.cmd # Maven-Wrapper-Skripte
```

## Bekanntes Problem (Build)

- Alle 15 Java-Quelldateien in diesem Repository (unter `src/main/java/`) beginnen derzeit mit einem UTF-8-BOM (`\ufeff`). Die oben beschriebene Ausführung von `./mvnw clean package` scheitert in der Compile-Phase mit dem javac-Fehler `illegal character: '\ufeff'`; **es wird kein WAR erzeugt**.
- Ansatz zur Fehlerbehebung: Speichern Sie die Java-Quelldateien zunächst als UTF-8 ohne BOM und führen Sie den Build anschließend erneut aus.
- Bisher nicht erfolgreich verifiziert: der Projekt-Build und die WAR-Erzeugung, die Datenbankverbindung sowie der Seitenaufruf nach dem Deployment. Die entsprechenden Schritte in diesem Dokument wurden in keiner realen Umgebung bestätigt; maßgeblich sind die Testergebnisse in Ihrer eigenen Umgebung.

## Mitwirken

Issues und Pull Requests sind willkommen:

1. Repository forken
2. Feature-Branch erstellen (`git checkout -b feature/amazing-feature`)
3. Änderungen committen (`git commit -m 'Add some amazing feature'`)
4. Auf den Branch pushen (`git push origin feature/amazing-feature`)
5. Pull Request öffnen

## Lizenz

Dieses Projekt ist unter der [Apache License 2.0](../../LICENSE) open source veröffentlicht. Details siehe die Dateien [LICENSE](../../LICENSE) und [NOTICE](../../NOTICE).
