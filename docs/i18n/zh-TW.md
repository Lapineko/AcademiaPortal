# AcademiaPortal

面向學術院系的門戶網站系統，用於發佈新聞資訊、管理輪播圖與附件，並透過基於角色的存取控制區分前台讀者與後台管理員。

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## 簡介

AcademiaPortal 是一個基於 Java EE（Servlet / JSP / JSTL）的學院門戶網站。前台面向師生公眾，按欄目展示學院概況、師資隊伍、教學通知等新聞內容，並支援首頁輪播圖；後台（APMS 管理系統）面向管理員，提供新聞、輪播圖和附件的視覺化維護。使用者透過帳號登入，系統根據角色（學生、教師、管理員等）控制對後台與特定新聞內容的存取權限。

## 核心特性

- **新聞發佈與管理**：建立、編輯、刪除和發佈新聞，支援欄目分類、置頂排序與瀏覽計數。
- **輪播圖管理**：維護首頁輪播圖片、標題與排序，可啟用或停用。
- **附件管理**：為新聞上傳和管理附件，單一檔案大小限制見部署描述檔配置（預設 10 MB）。
- **基於角色的存取控制**：登入驗證與會話管理，後台頁面僅對 `admin` / `adminteacher` 角色開放。
- **新聞存取權限**：按新聞的檢視權限與使用者角色過濾前台可見內容。
- **響應式前端頁面**：基於 HTML / CSS / JavaScript 的頁面，適配不同裝置。

## 技術棧

| 類別 | 技術 |
| --- | --- |
| 後端 | Java EE（Servlet 4.0、JSP、JSTL 1.2） |
| 前端 | HTML、CSS、JavaScript |
| 資料庫 | MySQL（mysql-connector-java 8.0.27） |
| 建置 | Maven 3.8.5（專案自帶 Maven Wrapper），封裝為 WAR |
| 執行環境 | JDK 8，相容 `javax.servlet` 命名空間的 Servlet 容器（如 Tomcat 9） |

## 快速開始

### 前置需求

- JDK 8 或更高版本
- MySQL 5.7 / 8.0
- Servlet 容器（如 Apache Tomcat 9）
- Maven 3.8+（或直接使用專案自帶的 `mvnw` / `mvnw.cmd`，無需單獨安裝）

### 1. 複製儲存庫

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. 初始化資料庫

建立資料庫並匯入專案提供的初始化腳本：

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`：建立新聞表（`news`）、新聞附件表（`NewsAttachment`）和輪播圖表（`Carousel`）。
- `src/main/2.sql`：建立使用者表（`Users`）並插入範例帳號資料。

### 3. 配置資料庫連線

資料庫連線參數位於 `src/main/java/com/academiaportal/util/SQLHelper.java`：

- 預設連線 `jdbc:mysql://localhost:3306/academiaportal`，使用者名稱為 `root`。
- 密碼優先讀取環境變數 `DB_PASSWORD`；未設定時使用程式中的預留值，請按實際環境修改該類別中的 `URL`、`USERNAME` 與 `PASSWORD` 常數。

### 4. 建置專案

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

按 `pom.xml` 配置，目標產物應為 `target/AcademiaPortal-1.0-SNAPSHOT.war`；受下方「已知問題（建置）」影響，目前直接建置不會產生該 WAR。

### 5. 部署並存取

將產生的 WAR 檔案部署到 Servlet 容器（如 Tomcat 的 `webapps` 目錄），啟動容器後透過瀏覽器存取。以下假設部署上下文路徑為 `/AcademiaPortal`（實際路徑取決於容器中的部署名稱）：

- 前台首頁：`http://localhost:8080/AcademiaPortal/index.jsp`
- 登入頁：`http://localhost:8080/AcademiaPortal/login.jsp`
- 後台管理：`http://localhost:8080/AcademiaPortal/APMS/admin.jsp`（需 `admin` 或 `adminteacher` 角色）

開發時也可以使用 IDE 的 `war_exploded` 方式直接執行。

## 使用指南

### 前台頁面

| 頁面 | 說明 |
| --- | --- |
| `index.jsp` | 首頁，展示輪播圖與各欄目新聞入口 |
| `newsList.jsp?type=...` | 按欄目分類瀏覽新聞列表（如 `collegeIntro`、`academicNotice` 等） |
| `news.jsp` | 新聞詳情頁，展示正文與附件 |
| `login.jsp` | 使用者登入入口 |

部分新聞設定了檢視權限，未登入或角色不符的存取會被 `NewsPermissionFilter` 攔截。

### 後台管理（APMS）

使用 `Users` 表中角色為 `admin` 或 `adminteacher` 的帳號登入後進入 `/APMS/admin.jsp`，可維護：

- **新聞管理**：發佈、編輯、刪除新聞，設定置頂與檢視權限。
- **輪播圖管理**：上傳、排序、啟用或停用首頁輪播圖。

`src/main/2.sql` 中的範例帳號僅供初次試用，部署前請替換為自己的帳號資料。

## 配置說明

| 配置項 | 位置 | 說明 |
| --- | --- | --- |
| 資料庫連線 | `src/main/java/com/academiaportal/util/SQLHelper.java` | 修改 `URL`、`USERNAME`、`PASSWORD` 常數；密碼支援 `DB_PASSWORD` 環境變數 |
| 上傳大小限制 | `src/main/webapp/WEB-INF/web.xml` | 各 Servlet 的 `multipart-config`（單檔預設最大 10 MB） |
| 頁面編碼 | `src/main/webapp/WEB-INF/web.xml` | JSP 統一 UTF-8 |

## 專案結構

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # 資料存取層（UserDAO、NewsDAO、CarouselDAO、NewsAttachmentDAO）
│   ├── entity/     # 實體類別（User、News、Carousel、NewsAttachment）
│   ├── filter/     # 過濾器（APMS 登入驗證、新聞存取權限）
│   ├── servlet/    # 控制器（Login、News、Carousel、NewsAttachment）
│   └── util/       # SQLHelper 資料庫工具類別
├── src/main/webapp/
│   ├── APMS/       # 後台管理頁面
│   ├── editer/     # 編輯器前端資源（JS/CSS）
│   ├── styles/     # 前台樣式
│   ├── images/     # 網站圖片
│   ├── error.jsp   # 錯誤頁面
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # 輪播圖表建表腳本
│   └── news.sql     # 新聞表建表腳本
├── src/main/1.sql  # 新聞、附件、輪播圖表結構
├── src/main/2.sql  # 使用者表及範例帳號
├── pom.xml         # Maven 建置配置
└── mvnw / mvnw.cmd # Maven Wrapper 腳本
```

## 已知問題（建置）

- 目前儲存庫全部 15 個 Java 原始檔（`src/main/java/` 下）開頭帶有 UTF-8 BOM（`\ufeff`）。直接執行上述 `./mvnw clean package` 會在 compile 階段因 javac 報錯 `illegal character: '\ufeff'` 而失敗，**不會產生 WAR**。
- 排查方向：先將 Java 原始檔另存為無 BOM 的 UTF-8 編碼，再重新執行建置。
- 尚未實際驗證成功的環節：專案建置與 WAR 產生、資料庫連線、部署後的頁面存取。本文件中的相關步驟均未在真實環境中驗證通過，請以實際環境的測試結果為準。

## 參與貢獻

歡迎提交 Issue 和 Pull Request：

1. Fork 本儲存庫
2. 建立特性分支（`git checkout -b feature/amazing-feature`）
3. 提交變更（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 開啟 Pull Request

## 授權條款

本專案基於 [Apache License 2.0](../../LICENSE) 開源，詳見 [LICENSE](../../LICENSE) 與 [NOTICE](../../NOTICE) 檔案。
