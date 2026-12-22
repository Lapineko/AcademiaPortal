# AcademiaPortal

대학 학부를 위한 포털 웹사이트 시스템으로, 뉴스 게시, 캐러셀 이미지 및 첨부 파일 관리를 제공하며 역할 기반 접근 제어를 통해 프런트엔드 이용자와 백오피스 관리자를 구분합니다.

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## 개요

AcademiaPortal은 Java EE(Servlet / JSP / JSTL) 기반의 대학 포털 웹사이트입니다. 프런트엔드는 학생, 교직원 및 일반 이용자를 대상으로 학부 소개, 교수진, 학사 공지 등의 뉴스를 섹션별로 보여 주며 홈페이지에 캐러셀을 제공합니다. 백엔드(APMS 관리 시스템)는 관리자에게 뉴스, 캐러셀 이미지, 첨부 파일을 시각적으로 유지 관리할 수 있는 도구를 제공합니다. 사용자는 계정으로 로그인하며, 시스템은 역할(학생, 교직원, 관리자 등)에 따라 백오피스 및 특정 뉴스 콘텐츠에 대한 접근을 제어합니다.

## 주요 기능

- **뉴스 게시 및 관리**: 뉴스 기사 작성, 편집, 삭제, 게시. 섹션 분류, 상단 고정, 조회수 카운터 지원.
- **캐러셀 관리**: 홈페이지 캐러셀 이미지, 제목, 순서를 관리하고 항목을 활성화하거나 비활성화할 수 있음.
- **첨부 파일 관리**: 뉴스 기사에 첨부 파일을 업로드하고 관리. 파일당 크기 제한은 배포 디스크립터에 설정됨(기본 10MB).
- **역할 기반 접근 제어**: 로그인 인증 및 세션 관리. 백오피스 페이지는 `admin` / `adminteacher` 역할에만 열려 있음.
- **뉴스 열람 권한**: 각 기사의 열람 권한과 사용자 역할에 따라 프런트엔드에 표시되는 콘텐츠를 필터링.
- **반응형 프런트엔드 페이지**: 다양한 기기에 적응하는 HTML / CSS / JavaScript 페이지.

## 기술 스택

| 분류 | 기술 |
| --- | --- |
| 백엔드 | Java EE(Servlet 4.0, JSP, JSTL 1.2) |
| 프런트엔드 | HTML, CSS, JavaScript |
| 데이터베이스 | MySQL(mysql-connector-java 8.0.27) |
| 빌드 | Maven 3.8.5(Maven Wrapper 포함), WAR로 패키징 |
| 실행 환경 | JDK 8, `javax.servlet` 네임스페이스와 호환되는 서블릿 컨테이너(예: Tomcat 9) |

## 빠른 시작

### 사전 요구 사항

- JDK 8 이상
- MySQL 5.7 / 8.0
- 서블릿 컨테이너(예: Apache Tomcat 9)
- Maven 3.8+(또는 포함된 `mvnw` / `mvnw.cmd` 사용 시 별도 설치 불필요)

### 1. 리포지토리 클론

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. 데이터베이스 초기화

데이터베이스를 생성하고 프로젝트에서 제공하는 초기화 스크립트를 가져옵니다.

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`: 뉴스 테이블(`news`), 뉴스 첨부 파일 테이블(`NewsAttachment`), 캐러셀 테이블(`Carousel`)을 생성합니다.
- `src/main/2.sql`: 사용자 테이블(`Users`)을 생성하고 샘플 계정 데이터를 삽입합니다.

### 3. 데이터베이스 연결 설정

데이터베이스 연결 매개변수는 `src/main/java/com/academiaportal/util/SQLHelper.java`에 있습니다.

- 기본적으로 `jdbc:mysql://localhost:3306/academiaportal`에 사용자 `root`로 연결합니다.
- 비밀번호는 환경 변수 `DB_PASSWORD`에서 먼저 읽으며, 설정되지 않은 경우 코드에 지정된 예시 값이 사용됩니다. 해당 클래스의 `URL`, `USERNAME`, `PASSWORD` 상수를 환경에 맞게 수정하세요.

### 4. 프로젝트 빌드

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

`pom.xml` 설정상 목표 산출물은 `target/AcademiaPortal-1.0-SNAPSHOT.war`이지만, 아래에 설명된 알려진 문제로 인해 현재 그대로 빌드해도 이 WAR는 생성되지 않습니다.

### 5. 배포 및 접속

생성된 WAR 파일을 서블릿 컨테이너(Tomcat의 `webapps` 디렉터리 등)에 배포하고 컨테이너를 시작합니다. 아래 URL은 배포 컨텍스트 경로가 `/AcademiaPortal`이라고 가정합니다(실제 경로는 컨테이너의 배포 이름에 따라 달라짐).

- 프런트엔드 홈: `http://localhost:8080/AcademiaPortal/index.jsp`
- 로그인 페이지: `http://localhost:8080/AcademiaPortal/login.jsp`
- 백오피스 관리: `http://localhost:8080/AcademiaPortal/APMS/admin.jsp`(`admin` 또는 `adminteacher` 역할 필요)

개발 중에는 IDE의 `war_exploded` 배포로 응용 프로그램을 직접 실행할 수도 있습니다.

## 사용 방법

### 프런트엔드 페이지

| 페이지 | 설명 |
| --- | --- |
| `index.jsp` | 캐러셀과 각 뉴스 섹션으로의 진입점을 보여 주는 홈페이지 |
| `newsList.jsp?type=...` | 섹션별 뉴스 목록 탐색(예: `collegeIntro`, `academicNotice`) |
| `news.jsp` | 본문과 첨부 파일을 보여 주는 뉴스 상세 페이지 |
| `login.jsp` | 사용자 로그인 |

일부 기사에는 열람 권한이 설정되어 있으며, 비로그인 사용자나 역할이 일치하지 않는 접근은 `NewsPermissionFilter`에 의해 차단됩니다.

### 백오피스 관리(APMS)

`Users` 테이블에서 역할이 `admin` 또는 `adminteacher`인 계정으로 로그인한 후 `/APMS/admin.jsp`를 열어 다음을 관리할 수 있습니다.

- **뉴스 관리**: 기사 게시, 편집, 삭제. 상단 고정 및 열람 권한 설정.
- **캐러셀 관리**: 홈페이지 캐러셀 이미지 업로드, 정렬, 활성화 또는 비활성화.

`src/main/2.sql`의 샘플 계정은 동작 확인용이며, 배포 전에 자체 계정 데이터로 교체하세요.

## 설정

| 항목 | 위치 | 비고 |
| --- | --- | --- |
| 데이터베이스 연결 | `src/main/java/com/academiaportal/util/SQLHelper.java` | `URL`, `USERNAME`, `PASSWORD` 상수 편집. 비밀번호는 환경 변수 `DB_PASSWORD`로 제공 가능 |
| 업로드 크기 제한 | `src/main/webapp/WEB-INF/web.xml` | 각 서블릿의 `multipart-config`(파일당 기본 10MB) |
| 페이지 인코딩 | `src/main/webapp/WEB-INF/web.xml` | JSP 페이지 전체 UTF-8 사용 |

## 프로젝트 구조

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # 데이터 접근 계층(UserDAO, NewsDAO, CarouselDAO, NewsAttachmentDAO)
│   ├── entity/     # 엔티티 클래스(User, News, Carousel, NewsAttachment)
│   ├── filter/     # 필터(APMS 로그인 인증, 뉴스 열람 권한)
│   ├── servlet/    # 컨트롤러(Login, News, Carousel, NewsAttachment)
│   └── util/       # 데이터베이스 유틸리티 SQLHelper
├── src/main/webapp/
│   ├── APMS/       # 백오피스 관리 페이지
│   ├── editer/     # 편집기 프런트엔드 리소스(JS/CSS)
│   ├── styles/     # 프런트엔드 스타일
│   ├── images/     # 사이트 이미지
│   ├── error.jsp   # 오류 페이지
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # 캐러셀 테이블 생성 스크립트
│   └── news.sql     # 뉴스 테이블 생성 스크립트
├── src/main/1.sql  # 뉴스, 첨부 파일, 캐러셀 테이블 스키마
├── src/main/2.sql  # 사용자 테이블 및 샘플 계정
├── pom.xml         # Maven 빌드 구성
└── mvnw / mvnw.cmd # Maven Wrapper 스크립트
```

## 알려진 문제(빌드)

- 이 리포지토리의 전체 15개 Java 소스 파일(`src/main/java/` 아래)은 현재 모두 UTF-8 BOM(`\ufeff`)으로 시작합니다. 위에 안내된 `./mvnw clean package`를 그대로 실행하면 compile 단계에서 javac 오류 `illegal character: '\ufeff'`로 실패하며, **WAR가 생성되지 않습니다**.
- 해결 방향: 먼저 Java 소스 파일을 BOM 없는 UTF-8로 다시 저장한 후 빌드를 재실행하세요.
- 아직 실제로 검증되지 않은 항목: 프로젝트 빌드 및 WAR 생성, 데이터베이스 연결, 배포 후 페이지 접근. 이 문서의 해당 단계는 실제 환경에서 확인되지 않았으므로 실제 환경의 테스트 결과를 기준으로 하세요.

## 기여

이슈와 Pull Request를 환영합니다.

1. 리포지토리 포크
2. 기능 브랜치 생성(`git checkout -b feature/amazing-feature`)
3. 변경 사항 커밋(`git commit -m 'Add some amazing feature'`)
4. 브랜치에 푸시(`git push origin feature/amazing-feature`)
5. Pull Request 열기

## 라이선스

이 프로젝트는 [Apache License 2.0](../../LICENSE)에 따라 오픈 소스로 공개됩니다. 자세한 내용은 [LICENSE](../../LICENSE) 및 [NOTICE](../../NOTICE) 파일을 참조하세요.
