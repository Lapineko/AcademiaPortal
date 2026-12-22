# AcademiaPortal

面向学术院系的门户网站系统，用于发布新闻资讯、管理轮播图与附件，并通过基于角色的访问控制区分前台读者与后台管理员。

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](README.md) | [正體中文](docs/i18n/zh-TW.md) | [English](docs/i18n/en.md) | [Français](docs/i18n/fr.md) | [Deutsch](docs/i18n/de.md) | [日本語](docs/i18n/ja.md) | [Español](docs/i18n/es.md) | [한국어](docs/i18n/ko.md)

## 简介

AcademiaPortal 是一个基于 Java EE（Servlet / JSP / JSTL）的学院门户网站。前台面向师生公众，按栏目展示学院概况、师资队伍、教学通知等新闻内容，并支持首页轮播图；后台（APMS 管理系统）面向管理员，提供新闻、轮播图和附件的可视化维护。用户通过账号登录，系统根据角色（学生、教师、管理员等）控制对后台与特定新闻内容的访问权限。

## 核心特性

- **新闻发布与管理**：创建、编辑、删除和发布新闻，支持栏目分类、置顶排序与浏览计数。
- **轮播图管理**：维护首页轮播图片、标题与排序，可启用或停用。
- **附件管理**：为新闻上传和管理附件，单个文件大小限制见部署描述符配置（默认 10 MB）。
- **基于角色的访问控制**：登录认证与会话管理，后台页面仅对 `admin` / `adminteacher` 角色开放。
- **新闻访问权限**：按新闻的查看权限与用户角色过滤前台可见内容。
- **响应式前端页面**：基于 HTML / CSS / JavaScript 的页面，适配不同设备。

## 技术栈

| 类别 | 技术 |
| --- | --- |
| 后端 | Java EE（Servlet 4.0、JSP、JSTL 1.2） |
| 前端 | HTML、CSS、JavaScript |
| 数据库 | MySQL（mysql-connector-java 8.0.27） |
| 构建 | Maven 3.8.5（项目自带 Maven Wrapper），打包为 WAR |
| 运行环境 | JDK 8，兼容 `javax.servlet` 命名空间的 Servlet 容器（如 Tomcat 9） |

## 快速开始

### 前置要求

- JDK 8 或更高版本
- MySQL 5.7 / 8.0
- Servlet 容器（如 Apache Tomcat 9）
- Maven 3.8+（或直接使用项目自带的 `mvnw` / `mvnw.cmd`，无需单独安装）

### 1. 克隆仓库

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. 初始化数据库

创建数据库并导入项目提供的初始化脚本：

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`：创建新闻表（`news`）、新闻附件表（`NewsAttachment`）和轮播图表（`Carousel`）。
- `src/main/2.sql`：创建用户表（`Users`）并插入示例账号数据。

### 3. 配置数据库连接

数据库连接参数位于 `src/main/java/com/academiaportal/util/SQLHelper.java`：

- 默认连接 `jdbc:mysql://localhost:3306/academiaportal`，用户名为 `root`。
- 密码优先读取环境变量 `DB_PASSWORD`；未设置时使用代码中的占位值，请按实际环境修改该类中的 `URL`、`USERNAME` 与 `PASSWORD` 常量。

### 4. 构建项目

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

按 `pom.xml` 配置，目标产物应为 `target/AcademiaPortal-1.0-SNAPSHOT.war`；受下方「已知问题（构建）」影响，当前直接构建不会生成该 WAR。

### 5. 部署并访问

将生成的 WAR 文件部署到 Servlet 容器（如 Tomcat 的 `webapps` 目录），启动容器后通过浏览器访问。以下假设部署上下文路径为 `/AcademiaPortal`（实际路径取决于容器中的部署名称）：

- 前台首页：`http://localhost:8080/AcademiaPortal/index.jsp`
- 登录页：`http://localhost:8080/AcademiaPortal/login.jsp`
- 后台管理：`http://localhost:8080/AcademiaPortal/APMS/admin.jsp`（需 `admin` 或 `adminteacher` 角色）

开发时也可以使用 IDE 的 `war_exploded` 方式直接运行。

## 使用指南

### 前台页面

| 页面 | 说明 |
| --- | --- |
| `index.jsp` | 首页，展示轮播图与各栏目新闻入口 |
| `newsList.jsp?type=...` | 按栏目分类浏览新闻列表（如 `collegeIntro`、`academicNotice` 等） |
| `news.jsp` | 新闻详情页，展示正文与附件 |
| `login.jsp` | 用户登录入口 |

部分新闻设置了查看权限，未登录或角色不符的访问会被 `NewsPermissionFilter` 拦截。

### 后台管理（APMS）

使用 `Users` 表中角色为 `admin` 或 `adminteacher` 的账号登录后进入 `/APMS/admin.jsp`，可维护：

- **新闻管理**：发布、编辑、删除新闻，设置置顶与查看权限。
- **轮播图管理**：上传、排序、启用或停用首页轮播图。

`src/main/2.sql` 中的示例账号仅供初次试用，部署前请替换为自己的账号数据。

## 配置说明

| 配置项 | 位置 | 说明 |
| --- | --- | --- |
| 数据库连接 | `src/main/java/com/academiaportal/util/SQLHelper.java` | 修改 `URL`、`USERNAME`、`PASSWORD` 常量；密码支持 `DB_PASSWORD` 环境变量 |
| 上传大小限制 | `src/main/webapp/WEB-INF/web.xml` | 各 Servlet 的 `multipart-config`（单文件默认最大 10 MB） |
| 页面编码 | `src/main/webapp/WEB-INF/web.xml` | JSP 统一 UTF-8 |

## 项目结构

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # 数据访问层（UserDAO、NewsDAO、CarouselDAO、NewsAttachmentDAO）
│   ├── entity/     # 实体类（User、News、Carousel、NewsAttachment）
│   ├── filter/     # 过滤器（APMS 登录鉴权、新闻访问权限）
│   ├── servlet/    # 控制器（Login、News、Carousel、NewsAttachment）
│   └── util/       # SQLHelper 数据库工具类
├── src/main/webapp/
│   ├── APMS/       # 后台管理页面
│   ├── editer/     # 编辑器前端资源（JS/CSS）
│   ├── styles/     # 前台样式
│   ├── images/     # 站点图片
│   ├── error.jsp   # 错误页面
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # 轮播图表建表脚本
│   └── news.sql     # 新闻表建表脚本
├── src/main/1.sql  # 新闻、附件、轮播图表结构
├── src/main/2.sql  # 用户表及示例账号
├── pom.xml         # Maven 构建配置
└── mvnw / mvnw.cmd # Maven Wrapper 脚本
```

## 已知问题（构建）

- 当前仓库全部 15 个 Java 源文件（`src/main/java/` 下）开头带有 UTF-8 BOM（`\ufeff`）。直接执行上述 `./mvnw clean package` 会在 compile 阶段因 javac 报错 `illegal character: '\ufeff'` 而失败，**不会生成 WAR**。
- 排查方向：先将 Java 源文件另存为无 BOM 的 UTF-8 编码，再重新执行构建。
- 尚未实际验证成功的环节：项目构建与 WAR 生成、数据库连接、部署后的页面访问。本文档中的相关步骤均未在真实环境中验证通过，请以实际环境的测试结果为准。

## 参与贡献

欢迎提交 Issue 和 Pull Request：

1. Fork 本仓库
2. 创建特性分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 打开 Pull Request

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 开源，详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE) 文件。
