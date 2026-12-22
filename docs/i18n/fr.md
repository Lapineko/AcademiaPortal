# AcademiaPortal

Un système de portail web pour les départements universitaires, permettant de publier des actualités, de gérer les carrousels d'images et les pièces jointes, et de distinguer les lecteurs du front-office des administrateurs du back-office grâce à un contrôle d'accès basé sur les rôles.

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Maven](https://img.shields.io/badge/Maven-3.8.5-red.svg)

**语言 / 語言 / Language / Langue / Sprache / 言語 / Idioma / 언어:** [简体中文](../../README.md) | [正體中文](zh-TW.md) | [English](en.md) | [Français](fr.md) | [Deutsch](de.md) | [日本語](ja.md) | [Español](es.md) | [한국어](ko.md)

## Présentation

AcademiaPortal est un portail de faculté basé sur Java EE (Servlet / JSP / JSTL). Le front-office s'adresse aux étudiants, aux enseignants et au public : il présente les actualités par rubrique (présentation de la faculté, corps enseignant, informations de la scolarité, etc.) avec un carrousel sur la page d'accueil. Le back-office (le système d'administration APMS) offre aux administrateurs des outils visuels pour gérer les actualités, les carrousels et les pièces jointes. Les utilisateurs se connectent avec un compte, et le système contrôle l'accès au back-office ainsi qu'à certains contenus d'actualités selon leur rôle (étudiant, enseignant, administrateur, etc.).

## Fonctionnalités clés

- **Publication et gestion des actualités** : créer, modifier, supprimer et publier des articles, avec classement par rubrique, épinglage et compteur de vues.
- **Gestion du carrousel** : gérer les images, les titres et l'ordre du carrousel de la page d'accueil ; activer ou désactiver des entrées.
- **Gestion des pièces jointes** : téléverser et gérer les pièces jointes des articles. La taille maximale par fichier est définie dans le descripteur de déploiement (10 Mo par défaut).
- **Contrôle d'accès basé sur les rôles** : authentification et gestion de session ; les pages du back-office sont réservées aux rôles `admin` / `adminteacher`.
- **Permissions de consultation des actualités** : filtrage du contenu du front-office selon la permission de lecture de chaque article et le rôle de l'utilisateur.
- **Pages front-office responsives** : pages HTML / CSS / JavaScript adaptées à différents appareils.

## Stack technique

| Catégorie | Technologie |
| --- | --- |
| Back-end | Java EE (Servlet 4.0, JSP, JSTL 1.2) |
| Front-end | HTML, CSS, JavaScript |
| Base de données | MySQL (mysql-connector-java 8.0.27) |
| Compilation | Maven 3.8.5 (Maven Wrapper inclus), empaquetage en WAR |
| Environnement d'exécution | JDK 8, conteneur de Servlets compatible avec l'espace de noms `javax.servlet` (par ex. Tomcat 9) |

## Démarrage rapide

### Prérequis

- JDK 8 ou supérieur
- MySQL 5.7 / 8.0
- Un conteneur de Servlets (par ex. Apache Tomcat 9)
- Maven 3.8+ (ou utilisez les scripts `mvnw` / `mvnw.cmd` inclus, sans installation séparée)

### 1. Cloner le dépôt

```bash
git clone https://github.com/Lapineko/AcademiaPortal.git
cd AcademiaPortal
```

### 2. Initialiser la base de données

Créez la base de données et importez les scripts d'initialisation fournis par le projet :

```bash
mysql -u root -p -e "CREATE DATABASE academiaportal CHARACTER SET utf8mb4;"
mysql -u root -p academiaportal < src/main/1.sql
mysql -u root -p academiaportal < src/main/2.sql
```

- `src/main/1.sql` : crée la table des actualités (`news`), la table des pièces jointes (`NewsAttachment`) et la table du carrousel (`Carousel`).
- `src/main/2.sql` : crée la table des utilisateurs (`Users`) et insère des comptes d'exemple.

### 3. Configurer la connexion à la base de données

Les paramètres de connexion se trouvent dans `src/main/java/com/academiaportal/util/SQLHelper.java` :

- Par défaut, la connexion utilise `jdbc:mysql://localhost:3306/academiaportal` avec l'utilisateur `root`.
- Le mot de passe est lu en priorité depuis la variable d'environnement `DB_PASSWORD` ; à défaut, la valeur de remplacement dans le code est utilisée. Adaptez les constantes `URL`, `USERNAME` et `PASSWORD` de cette classe à votre environnement.

### 4. Compiler le projet

```bash
# Linux / macOS
./mvnw clean package

# Windows
mvnw.cmd clean package
```

Selon la configuration du `pom.xml`, l'artefact cible est `target/AcademiaPortal-1.0-SNAPSHOT.war` ; toutefois, en raison du problème connu décrit ci-dessous, la compilation telle quelle ne produit actuellement pas ce WAR.

### 5. Déployer et accéder

Déployez le fichier WAR généré dans un conteneur de Servlets (par exemple le répertoire `webapps` de Tomcat), puis démarrez le conteneur. Les URL ci-dessous supposent un chemin de contexte de déploiement `/AcademiaPortal` (le chemin réel dépend du nom de déploiement dans votre conteneur) :

- Accueil front-office : `http://localhost:8080/AcademiaPortal/index.jsp`
- Page de connexion : `http://localhost:8080/AcademiaPortal/login.jsp`
- Administration back-office : `http://localhost:8080/AcademiaPortal/APMS/admin.jsp` (rôle `admin` ou `adminteacher` requis)

En développement, vous pouvez aussi exécuter l'application directement depuis votre IDE avec un déploiement `war_exploded`.

## Utilisation

### Pages du front-office

| Page | Description |
| --- | --- |
| `index.jsp` | Page d'accueil avec le carrousel et les accès aux rubriques d'actualités |
| `newsList.jsp?type=...` | Consultation des actualités par rubrique (par ex. `collegeIntro`, `academicNotice`) |
| `news.jsp` | Page de détail d'une actualité, avec le corps et les pièces jointes |
| `login.jsp` | Connexion utilisateur |

Certains articles ont des permissions de lecture définies ; les accès anonymes ou avec un rôle non correspondant sont bloqués par `NewsPermissionFilter`.

### Administration back-office (APMS)

Connectez-vous avec un compte dont le rôle dans la table `Users` est `admin` ou `adminteacher`, puis ouvrez `/APMS/admin.jsp` pour gérer :

- **Gestion des actualités** : publier, modifier, supprimer des articles ; configurer l'épinglage et les permissions de lecture.
- **Gestion du carrousel** : téléverser, ordonner, activer ou désactiver les images du carrousel de la page d'accueil.

Les comptes d'exemple dans `src/main/2.sql` sont fournis uniquement pour vos premiers essais ; remplacez-les par vos propres données de compte avant le déploiement.

## Configuration

| Élément | Emplacement | Notes |
| --- | --- | --- |
| Connexion à la base de données | `src/main/java/com/academiaportal/util/SQLHelper.java` | Modifier les constantes `URL`, `USERNAME` et `PASSWORD` ; le mot de passe peut être fourni via la variable d'environnement `DB_PASSWORD` |
| Limites de taille de téléversement | `src/main/webapp/WEB-INF/web.xml` | `multipart-config` de chaque Servlet (10 Mo par fichier par défaut) |
| Encodage des pages | `src/main/webapp/WEB-INF/web.xml` | Pages JSP en UTF-8 partout |

## Structure du projet

```text
AcademiaPortal/
├── src/main/java/com/academiaportal/
│   ├── dao/        # Couche d'accès aux données (UserDAO, NewsDAO, CarouselDAO, NewsAttachmentDAO)
│   ├── entity/     # Classes d'entités (User, News, Carousel, NewsAttachment)
│   ├── filter/     # Filtres (authentification APMS, permission de lecture des actualités)
│   ├── servlet/    # Contrôleurs (Login, News, Carousel, NewsAttachment)
│   └── util/       # Classe utilitaire de base de données SQLHelper
├── src/main/webapp/
│   ├── APMS/       # Pages d'administration back-office
│   ├── editer/     # Ressources front-end de l'éditeur (JS/CSS)
│   ├── styles/     # Styles du front-office
│   ├── images/     # Images du site
│   ├── error.jsp   # Page d'erreur
│   └── WEB-INF/web.xml
├── src/main/resources/
│   ├── carousel.sql # Script de la table carrousel
│   └── news.sql     # Script de la table actualités
├── src/main/1.sql  # Schémas des tables actualités, pièces jointes et carrousel
├── src/main/2.sql  # Table des utilisateurs et comptes d'exemple
├── pom.xml         # Configuration de la compilation Maven
└── mvnw / mvnw.cmd # Scripts Maven Wrapper
```

## Problème connu (compilation)

- Les 15 fichiers source Java du dépôt (dans `src/main/java/`) commencent actuellement tous par un BOM UTF-8 (`\ufeff`). L'exécution de `./mvnw clean package` comme indiqué ci-dessus échoue à la phase compile avec l'erreur javac `illegal character: '\ufeff'`, et **aucun WAR n'est produit**.
- Piste de résolution : réenregistrez les fichiers source Java en UTF-8 sans BOM, puis relancez la compilation.
- Points non vérifiés en pratique : la compilation du projet et la génération du WAR, la connexion à la base de données et l'accès aux pages après déploiement. Les étapes correspondantes de ce document n'ont pas été confirmées dans un environnement réel ; fiez-vous aux résultats de vos propres tests.

## Contribuer

Les Issues et Pull Requests sont les bienvenues :

1. Forkez le dépôt
2. Créez une branche de fonctionnalité (`git checkout -b feature/amazing-feature`)
3. Validez vos changements (`git commit -m 'Add some amazing feature'`)
4. Poussez vers la branche (`git push origin feature/amazing-feature`)
5. Ouvrez une Pull Request

## Licence

Ce projet est open source sous [Apache License 2.0](../../LICENSE). Voir les fichiers [LICENSE](../../LICENSE) et [NOTICE](../../NOTICE) pour plus de détails.
