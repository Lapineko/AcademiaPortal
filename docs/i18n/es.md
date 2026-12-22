# AcademiaPortal

Un sistema de portal web para departamentos académicos, utilizado para publicar noticias, gestionar imágenes de carrusel y archivos adjuntos, y distinguir entre lectores del front-end y administradores del back-end mediante control de acceso basado en roles.

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## Descripción general

AcademiaPortal es un portal web de facultad basado en Java EE (Servlet / JSP / JSTL). El front-end está dirigido a estudiantes, profesores y público en general: presenta las noticias organizadas por secciones (presentación de la facultad, profesorado, avisos académicos, etc.) con un carrusel en la página de inicio. El back-end (el sistema de administración APMS) ofrece a los administradores herramientas visuales para mantener noticias, imágenes de carrusel y archivos adjuntos. Los usuarios inician sesión con una cuenta y el sistema controla el acceso al back-end y a contenidos de noticias específicos según su rol (estudiante, profesor, administrador, etc.).

## Características principales

- **Publicación y gestión de noticias**: crear, editar, eliminar y publicar artículos, con clasificación por secciones, fijado y contador de visitas.
- **Gestión del carrusel**: mantener las imágenes, los títulos y el orden del carrusel de la página de inicio; activar o desactivar entradas.
- **Gestión de adjuntos**: subir y administrar archivos adjuntos de las noticias. El tamaño máximo por archivo se configura en el descriptor de despliegue (10 MB de forma predeterminada).
- **Control de acceso basado en roles**: autenticación de inicio de sesión y gestión de sesiones; las páginas del back-end solo están abiertas a los roles `admin` / `adminteacher`.
- **Permisos de lectura de noticias**: filtrado del contenido del front-end según el permiso de visualización de cada artículo y el rol del usuario.
- **Páginas front-end responsivas**: páginas HTML / CSS / JavaScript adaptadas a distintos dispositivos.

## Stack tecnológico

| Categoría | Tecnología |
| --- | --- |
| Back-end | Java EE (Servlet 4.0, JSP, JSTL 1.2) |
| Front-end | HTML, CSS, JavaScript |
| Base de datos | MySQL (mysql-connector-java 8.0.27) |
| Compilación | Maven 3.8.5 (Maven Wrapper incluido), empaquetado como WAR |
| Entorno de ejecución | JDK 8, contenedor de Servlets compatible con el espacio de nombres `javax.servlet` (p. ej. Tomcat 9) |

## Inicio rápido

### Requisitos previos

- JDK 8 o superior
- MySQL 5.7 / 8.0
- Un contenedor de Servlets (p. ej. Apache Tomcat 9)
- Maven 3.8+ (o use los scripts incluidos `mvnw` / `mvnw.cmd`, sin instalación adicional)

### 1. Clonar el repositorio

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. Inicializar la base de datos

Cree la base de datos e importe los scripts de inicialización proporcionados por el proyecto:

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`: crea la tabla de noticias (`news`), la tabla de adjuntos (`NewsAttachment`) y la tabla del carrusel (`Carousel`).
- `src/main/2.sql`: crea la tabla de usuarios (`Users`) e inserta datos de cuentas de ejemplo.

### 3. Configurar la conexión a la base de datos

Los parámetros de conexión se encuentran en `src/main/java/com/academiaportal/util/SQLHelper.java`:

- De forma predeterminada se conecta a `jdbc:mysql://localhost:3306/academiaportal` con el usuario `root`.
- La contraseña se lee primero de la variable de entorno `DB_PASSWORD`; si no está definida, se usa el valor de marcador de posición del código. Ajuste las constantes `URL`, `USERNAME` y `PASSWORD` de esa clase según su entorno.

### 4. Compilar el proyecto

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

Según la configuración del `pom.xml`, el artefacto objetivo es `target/AcademiaPortal-1.0-SNAPSHOT.war`; sin embargo, debido al problema conocido descrito abajo, la compilación directa actual no genera este WAR.

### 5. Desplegar y acceder

Despliegue el archivo WAR generado en un contenedor de Servlets (por ejemplo, el directorio `webapps` de Tomcat) e inicie el contenedor. Las URL siguientes suponen una ruta de contexto de despliegue `/AcademiaPortal` (la ruta real depende del nombre de despliegue en su contenedor):

- Inicio del front-end: `http://localhost:8080/AcademiaPortal/index.jsp`
- Página de inicio de sesión: `http://localhost:8080/AcademiaPortal/login.jsp`
- Administración del back-end: `http://localhost:8080/AcademiaPortal/APMS/admin.jsp` (requiere el rol `admin` o `adminteacher`)

Durante el desarrollo también puede ejecutar la aplicación directamente desde su IDE con un despliegue `war_exploded`.

## Uso

### Páginas del front-end

| Página | Descripción |
| --- | --- |
| `index.jsp` | Página de inicio con el carrusel y los accesos a cada sección de noticias |
| `newsList.jsp?type=...` | Explorar la lista de noticias por sección (p. ej. `collegeIntro`, `academicNotice`) |
| `news.jsp` | Página de detalle de una noticia, con el cuerpo y los adjuntos |
| `login.jsp` | Inicio de sesión de usuario |

Algunos artículos tienen permisos de visualización configurados; los accesos anónimos o con un rol no correspondiente son bloqueados por `NewsPermissionFilter`.

### Administración del back-end (APMS)

Inicie sesión con una cuenta cuyo rol en la tabla `Users` sea `admin` o `adminteacher` y abra `/APMS/admin.jsp` para mantener:

- **Gestión de noticias**: publicar, editar y eliminar artículos; configurar el fijado y los permisos de visualización.
- **Gestión del carrusel**: subir, ordenar, activar o desactivar las imágenes del carrusel de la página de inicio.

Las cuentas de ejemplo de `src/main/2.sql` son solo para las primeras pruebas; sustitúyalas por sus propios datos de cuenta antes del despliegue.

## Configuración

| Elemento | Ubicación | Notas |
| --- | --- | --- |
| Conexión a la base de datos | `src/main/java/com/academiaportal/util/SQLHelper.java` | Edite las constantes `URL`, `USERNAME` y `PASSWORD`; la contraseña puede proporcionarse mediante la variable de entorno `DB_PASSWORD` |
| Límites de tamaño de subida | `src/main/webapp/WEB-INF/web.xml` | `multipart-config` de cada Servlet (10 MB por archivo de forma predeterminada) |
| Codificación de páginas | `src/main/webapp/WEB-INF/web.xml` | Páginas JSP en UTF-8 en todo el sitio |

## Estructura del proyecto

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # Capa de acceso a datos (UserDAO, NewsDAO, CarouselDAO, NewsAttachmentDAO)
│   ├── entity/     # Clases de entidad (User, News, Carousel, NewsAttachment)
│   ├── filter/     # Filtros (autenticación de login APMS, permisos de lectura de noticias)
│   ├── servlet/    # Controladores (Login, News, Carousel, NewsAttachment)
│   └── util/       # Clase de utilidad de base de datos SQLHelper
├── src/main/webapp/
│   ├── APMS/       # Páginas de administración del back-end
│   ├── editer/     # Recursos front-end del editor (JS/CSS)
│   ├── styles/     # Estilos del front-end
│   ├── images/     # Imágenes del sitio
│   ├── error.jsp   # Página de error
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # Script de la tabla carrusel
│   └── news.sql     # Script de la tabla de noticias
├── src/main/1.sql  # Esquemas de las tablas de noticias, adjuntos y carrusel
├── src/main/2.sql  # Tabla de usuarios y cuentas de ejemplo
├── pom.xml         # Configuración de compilación de Maven
└── mvnw / mvnw.cmd # Scripts de Maven Wrapper
```

## Problema conocido (compilación)

- Los 15 archivos fuente Java del repositorio (en `src/main/java/`) comienzan actualmente todos con un BOM UTF-8 (`\ufeff`). Ejecutar `./mvnw clean package` como se indica arriba falla en la fase compile con el error de javac `illegal character: '\ufeff'`, y **no se genera ningún WAR**.
- Dirección de solución: guarde primero los archivos fuente Java como UTF-8 sin BOM y vuelva a ejecutar la compilación.
- Aspectos aún no verificados en la práctica: la compilación del proyecto y la generación del WAR, la conexión a la base de datos y el acceso a las páginas tras el despliegue. Los pasos correspondientes de este documento no se han confirmado en un entorno real; confíe en los resultados de sus propias pruebas.

## Contribuir

¡Las Issues y los Pull Requests son bienvenidos!

1. Haga un fork del repositorio
2. Cree una rama de función (`git checkout -b feature/amazing-feature`)
3. Confirme sus cambios (`git commit -m 'Add some amazing feature'`)
4. Envíe la rama (`git push origin feature/amazing-feature`)
5. Abra un Pull Request

## Licencia

Este proyecto es de código abierto bajo la [Apache License 2.0](../../LICENSE). Consulte los archivos [LICENSE](../../LICENSE) y [NOTICE](../../NOTICE) para más detalles.
