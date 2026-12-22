# AcademiaPortal

大学の学部・学科向けポータルサイトシステム。ニュースの公開、カルーセル画像や添付ファイルの管理を行い、ロールベースのアクセス制御によりフロント利用者とバックオフィス管理者を区別します。

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## 概要

AcademiaPortal は Java EE（Servlet / JSP / JSTL）ベースの学部ポータルサイトです。フロントは学生・教職員および一般利用者に向けて、学部紹介、教員組織、教務通知などのニュースをカテゴリ別に表示し、トップページにはカルーセルを備えます。バックオフィス（APMS 管理システム）では、管理者がニュース、カルーセル画像、添付ファイルを画面上で保守できます。ユーザーはアカウントでログインし、ロール（学生、教員、管理者など）に応じてバックオフィスや特定のニュースコンテンツへのアクセスが制御されます。

## 主な機能

- **ニュースの公開・管理**: ニュースの作成・編集・削除・公開。カテゴリ分類、固定表示（ピン留め）、閲覧数カウンターに対応。
- **カルーセル管理**: トップページのカルーセル画像・タイトル・表示順を管理し、有効化・無効化を切り替え可能。
- **添付ファイル管理**: ニュースへの添付ファイルのアップロードと管理。1ファイルあたりのサイズ上限はデプロイ記述子で設定（既定 10 MB）。
- **ロールベースのアクセス制御**: ログイン認証とセッション管理。バックオフィスのページは `admin` / `adminteacher` ロールのみに公開。
- **ニュースの閲覧権限**: 各記事の閲覧権限とユーザーのロールに応じて、フロントに表示する内容をフィルタリング。
- **レスポンシブなフロントページ**: HTML / CSS / JavaScript による、さまざまなデバイスに対応したページ。

## 技術スタック

| カテゴリ | 技術 |
| --- | --- |
| バックエンド | Java EE（Servlet 4.0、JSP、JSTL 1.2） |
| フロントエンド | HTML、CSS、JavaScript |
| データベース | MySQL（mysql-connector-java 8.0.27） |
| ビルド | Maven 3.8.5（Maven Wrapper 同梱）、WAR 形式でパッケージング |
| 実行環境 | JDK 8、`javax.servlet` 名前空間互換の Servlet コンテナ（Tomcat 9 など） |

## クイックスタート

### 前提条件

- JDK 8 以降
- MySQL 5.7 / 8.0
- Servlet コンテナ（Apache Tomcat 9 など）
- Maven 3.8+（同梱の `mvnw` / `mvnw.cmd` を使う場合は個別のインストールは不要）

### 1. リポジトリをクローン

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. データベースを初期化

データベースを作成し、プロジェクト付属の初期化スクリプトをインポートします。

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql`: ニュース表（`news`）、ニュース添付ファイル表（`NewsAttachment`）、カルーセル表（`Carousel`）を作成します。
- `src/main/2.sql`: ユーザー表（`Users`）を作成し、サンプルアカウントデータを投入します。

### 3. データベース接続を設定

データベース接続パラメータは `src/main/java/com/academiaportal/util/SQLHelper.java` にあります。

- 既定では `jdbc:mysql://localhost:3306/academiaportal` にユーザー `root` で接続します。
- パスワードは環境変数 `DB_PASSWORD` から優先的に読み込まれます。未設定の場合はコード内のプレースホルダー値が使われるため、このクラスの `URL`、`USERNAME`、`PASSWORD` 定数を環境に合わせて修正してください。

### 4. プロジェクトをビルド

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

`pom.xml` の設定上の目標成果物は `target/AcademiaPortal-1.0-SNAPSHOT.war` ですが、後述の既知の問題により、現状そのままビルドしてもこの WAR は生成されません。

### 5. デプロイとアクセス

生成された WAR ファイルを Servlet コンテナ（Tomcat の `webapps` ディレクトリなど）にデプロイし、コンテナを起動します。以下の URL はデプロイのコンテキストパスが `/AcademiaPortal` であることを想定しています（実際のパスはコンテナ上のデプロイ名によります）。

- フロント トップページ: `http://localhost:8080/AcademiaPortal/index.jsp`
- ログインページ: `http://localhost:8080/AcademiaPortal/login.jsp`
- バックオフィス管理: `http://localhost:8080/AcademiaPortal/APMS/admin.jsp`（`admin` または `adminteacher` ロールが必要）

開発時は IDE の `war_exploded` デプロイで直接実行することもできます。

## 使い方

### フロントページ

| ページ | 説明 |
| --- | --- |
| `index.jsp` | トップページ。カルーセルと各ニュースカテゴリへの入口を表示 |
| `newsList.jsp?type=...` | カテゴリ別のニュース一覧（例: `collegeIntro`、`academicNotice`） |
| `news.jsp` | ニュース詳細ページ。本文と添付ファイルを表示 |
| `login.jsp` | ユーザーログイン |

一部の記事には閲覧権限が設定されており、未ログンユーザーやロールが一致しないアクセスは `NewsPermissionFilter` によってブロックされます。

### バックオフィス管理（APMS）

`Users` 表でロールが `admin` または `adminteacher` のアカウントでログインし、`/APMS/admin.jsp` を開くと以下を保守できます。

- **ニュース管理**: 記事の公開・編集・削除、固定表示や閲覧権限の設定。
- **カルーセル管理**: トップページのカルーセル画像のアップロード、並べ替え、有効化・無効化。

`src/main/2.sql` のサンプルアカウントは動作確認用です。デプロイ前に独自のアカウントデータへ置き換えてください。

## 設定

| 項目 | 場所 | 備考 |
| --- | --- | --- |
| データベース接続 | `src/main/java/com/academiaportal/util/SQLHelper.java` | `URL`、`USERNAME`、`PASSWORD` 定数を編集。パスワードは環境変数 `DB_PASSWORD` で指定可能 |
| アップロードサイズ上限 | `src/main/webapp/WEB-INF/web.xml` | 各 Servlet の `multipart-config`（1ファイル既定 10 MB） |
| ページエンコーディング | `src/main/webapp/WEB-INF/web.xml` | JSP はすべて UTF-8 |

## プロジェクト構成

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # データアクセス層（UserDAO、NewsDAO、CarouselDAO、NewsAttachmentDAO）
│   ├── entity/     # エンティティクラス（User、News、Carousel、NewsAttachment）
│   ├── filter/     # フィルター（APMS ログイン認証、ニュース閲覧権限）
│   ├── servlet/    # コントローラー（Login、News、Carousel、NewsAttachment）
│   └── util/       # データベースユーティリティ SQLHelper
├── src/main/webapp/
│   ├── APMS/       # バックオフィス管理ページ
│   ├── editer/     # エディターのフロントエンドリソース（JS/CSS）
│   ├── styles/     # フロント用スタイル
│   ├── images/     # サイト画像
│   ├── error.jsp   # エラーページ
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # カルーセル表の作成スクリプト
│   └── news.sql     # ニュース表の作成スクリプト
├── src/main/1.sql  # ニュース・添付ファイル・カルーセルのテーブル定義
├── src/main/2.sql  # ユーザー表とサンプルアカウント
├── pom.xml         # Maven ビルド設定
└── mvnw / mvnw.cmd # Maven Wrapper スクリプト
```

## 既知の問題（ビルド）

- 本リポジトリの全 15 個の Java ソースファイル（`src/main/java/` 配下）は、現在いずれも先頭に UTF-8 の BOM（`\ufeff`）が付いています。上記の `./mvnw clean package` をそのまま実行すると、compile フェーズで javac のエラー `illegal character: '\ufeff'` により失敗し、**WAR は生成されません**。
- 対処の方向性：まず Java ソースファイルを BOM なしの UTF-8 で保存し直してから、ビルドを再実行してください。
- 実際には未検証の項目：プロジェクトのビルドと WAR の生成、データベース接続、デプロイ後のページアクセス。本ドキュメントの該当手順は実環境で確認できていないため、実際の環境でのテスト結果を優先してください。

## コントリビューション

Issue や Pull Request を歓迎します。

1. リポジトリを Fork する
2. フィーチャーブランチを作成（`git checkout -b feature/amazing-feature`）
3. 変更をコミット（`git commit -m 'Add some amazing feature'`）
4. ブランチへプッシュ（`git push origin feature/amazing-feature`）
5. Pull Request を開く

## ライセンス

本プロジェクトは [Apache License 2.0](../../LICENSE) の下でオープンソース化されています。詳細は [LICENSE](../../LICENSE) および [NOTICE](../../NOTICE) ファイルを参照してください。
