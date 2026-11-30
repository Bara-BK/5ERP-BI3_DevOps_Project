# DevOps-AppGestionDesProjets

Ce dépôt contient un projet **Spring Boot** (backend) et **Angular** (frontend) utilisé dans le cadre du module **DevOps** (ESPRIT).  
Autour de l'application (backend **et** frontend), une chaîne DevOps complète a été mise en place : **Git → Jenkins → Maven → SonarQube → Docker Hub → Docker Compose → Prometheus / Grafana**.

---

## 📑 Sommaire

1. [Architecture DevOps](#-architecture-devops)
2. [Structure du projet](#-structure-du-projet)
3. [Modèle de données](#-modèle-de-données)
4. [Prérequis](#️-prérequis)
5. [Configuration de la base de données](#️-configuration-de-la-base-de-données)
6. [Lancer le projet en local](#-lancer-le-projet-en-local)
7. [Endpoints REST](#-endpoints-rest-disponibles)
8. [Commandes Maven](#-commandes-maven)
9. [Analyse de qualité : SonarQube](#-analyse-de-qualité--sonarqube)
10. [Pipeline Jenkins (CI/CD)](#-pipeline-jenkins-cicd)
11. [Docker et Docker Compose](#-docker-et-docker-compose)
12. [Monitoring : Prometheus et Grafana](#-monitoring--prometheus-et-grafana)
13. [Dépannage](#-dépannage)
14. [Stack technique](#️-stack-technique)
15. [Améliorations à venir](#-améliorations-à-venir)

---

## 🏗️ Architecture DevOps

```
Développeur ──push──> GitHub ──pull──> Jenkins ──build──> Maven
                                          │
                                          ├──analyse──> SonarQube (:9000)
                                          │
                                          ├──build/push──> Docker Hub
                                          │
                                          └──deploy──> Docker Compose
                                                         ├─ gp-app   (Spring Boot, :8081)
                                                         ├─ gp-mysql (MySQL 8)
                                                         ├─ gp-frontend (Angular + Nginx, :4200)
                                                         ├─ Prometheus (:9090)
                                                         └─ Grafana    (:3000)
```

Environnement : Ubuntu 22.04 sous WSL 2, Java 21 (cible de compilation Java 17), Maven Wrapper, Docker Engine.

| Élément | Valeur |
|---|---|
| Dépôt Git | `5ERP-BI3_DevOps_Project` |
| Image Docker | `barabk/5erp-bi3_devops_project:latest` |
| Clé projet SonarQube | `gestion-projets` |
| Projet Compose | `gestion-projets` |

---

## 📁 Structure du projet

```
DevOps-AppGestionDesProjets/
├── backend/                 # API REST Spring Boot (Java 17/21, Maven, Actuator, Micrometer)
│   ├── src/
│   │   └── main/java/tn/esprit/backend/
│   │       ├── entity/
│   │       ├── repository/
│   │       ├── service/
│   │       └── controller/
│   ├── Dockerfile           # Image Docker du backend
│   ├── mvnw / mvnw.cmd      # Maven Wrapper
│   └── pom.xml
├── frontend/                # Application Angular 22 (Node.js, npm, Nginx)
│   ├── src/
│   │   └── app/
│   │       ├── models/
│   │       ├── services/
│   │       ├── components/
│   │       └── pages/
│   ├── Dockerfile           # Image Docker du frontend (build Node + Nginx)
│   └── package.json
├── docker-compose.yml       # MySQL + Backend + Frontend + Prometheus + Grafana
├── prometheus.yml           # Configuration du scraping Prometheus
├── Jenkinsfile              # Pipeline CI/CD
└── README.md
```

---

## 🧩 Modèle de données

Le projet simule une application de gestion de projets pour une organisation composée d'entreprises, d'équipes et de projets.

| Entité | Description |
|---|---|
| `Entreprise` | Possède un nom et une adresse, regroupe plusieurs équipes |
| `Equipe` | Appartient à une entreprise, a un nom et une spécialité, travaille sur plusieurs projets |
| `Projet` | Sujet de travail partagé entre plusieurs équipes |
| `ProjetDetaille` | Détails techniques d'un projet : technologie, coût provisoire, date de début |

---

## ⚙️ Prérequis

| Outil | Version minimale | Vérification |
|---|---|---|
| Java JDK | 17 | `java -version` |
| Maven | 3.8+ (ou utiliser `./mvnw`) | `mvn -version` |
| Node.js | 18+ | `node -v` |
| npm | 9+ | `npm -v` |
| Angular CLI | 22+ | `ng version` |
| MySQL | 8.0+ | `mysql --version` |
| Docker + Compose | récent | `docker --version` / `docker compose version` |
| Jenkins | 2.x LTS | `systemctl status jenkins` |

> Le projet fournit le **Maven Wrapper** (`./mvnw`), ce qui évite de dépendre de la version de Maven installée sur la machine.

---

## 🗄️ Configuration de la base de données

Le backend se connecte à une base **MySQL**. Les paramètres se trouvent dans `backend/src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/test_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update

server.port=8081
management.endpoints.web.exposure.include=health,info,prometheus
```

> La base `test_db` est créée automatiquement au premier démarrage.  
> Le port `8081` évite le conflit avec Jenkins, qui utilise `8080`.  
> Dans Docker Compose, l'URL de la base est surchargée par des variables d'environnement (hôte `mysql` au lieu de `localhost`).

Démarrer un MySQL local pour le développement et les tests Maven :

```bash
docker run -d --name mysql-db --restart unless-stopped -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root mysql:8
```

---

## 🚀 Lancer le projet en local

### 1. Backend : Spring Boot

```bash
cd backend
./mvnw spring-boot:run
```

Le backend démarre sur **http://localhost:8081**.  
Pour vérifier : ouvrir `http://localhost:8081/entreprise/all` → doit retourner `[]`.

### 2. Frontend : Angular

> Ouvrir un **second terminal** sans fermer celui du backend.

```bash
cd frontend
npm install        # première fois uniquement
ng serve -o
```

L'application s'ouvre sur **http://localhost:4200**.

---

## 🔌 Endpoints REST disponibles

### Entreprise : `/entreprise`
| Méthode | URL | Description |
|---|---|---|
| GET | `/entreprise/all` | Lister toutes les entreprises |
| GET | `/entreprise/get/{id}` | Obtenir une entreprise par ID |
| POST | `/entreprise/add` | Ajouter une entreprise |
| PUT | `/entreprise/update` | Modifier une entreprise |
| DELETE | `/entreprise/delete/{id}` | Supprimer une entreprise |

### Equipe : `/equipe`
| Méthode | URL | Description |
|---|---|---|
| GET | `/equipe/all` | Lister toutes les équipes |
| GET | `/equipe/get/{id}` | Obtenir une équipe par ID |
| POST | `/equipe/add` | Ajouter une équipe |
| PUT | `/equipe/update` | Modifier une équipe |
| DELETE | `/equipe/delete/{id}` | Supprimer une équipe |
| PUT | `/equipe/assign-entreprise/{equipeId}/{entrepriseId}` | Affecter une équipe à une entreprise |
| PUT | `/equipe/assign-projet/{equipeId}/{projetId}` | Affecter une équipe à un projet |

### Projet : `/projet`
| Méthode | URL | Description |
|---|---|---|
| GET | `/projet/all` | Lister tous les projets |
| GET | `/projet/get/{id}` | Obtenir un projet par ID |
| POST | `/projet/add` | Ajouter un projet |
| PUT | `/projet/update` | Modifier un projet |
| DELETE | `/projet/delete/{id}` | Supprimer un projet |

### Projet Détaillé : `/projet-detaille`
| Méthode | URL | Description |
|---|---|---|
| GET | `/projet-detaille/all` | Lister tous les projets détaillés |
| GET | `/projet-detaille/get/{id}` | Obtenir un projet détaillé par ID |
| POST | `/projet-detaille/add` | Ajouter un projet détaillé |
| PUT | `/projet-detaille/update` | Modifier un projet détaillé |
| DELETE | `/projet-detaille/delete/{id}` | Supprimer un projet détaillé |
| PUT | `/projet-detaille/assign-projet/{pdId}/{projetId}` | Affecter à un projet |

---

## 🔨 Commandes Maven

À exécuter depuis le dossier `backend/` :

```bash
./mvnw clean        # supprime target/
./mvnw compile      # compile les sources
./mvnw test         # exécute les tests (nécessite MySQL sur localhost:3306)
./mvnw package      # génère target/backend-1.0.0.jar
./mvnw install      # installe le jar dans le dépôt Maven local
```

---

## 🔍 Analyse de qualité : SonarQube

SonarQube tourne dans un conteneur Docker :

```bash
docker run -d --name sonarqube --restart unless-stopped -p 9000:9000 sonarqube:lts-community
```

Interface : **http://localhost:9000** (clé du projet : `gestion-projets`).

Lancer une analyse manuellement (le token se génère dans *My Account → Security*, il ne doit **jamais** être commité) :

```bash
cd backend
./mvnw verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
  -Dsonar.projectKey=gestion-projets \
  -Dsonar.projectName=gestion-projets \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=<TOKEN>
```

> Le nom complet du plugin est nécessaire : le préfixe court `sonar:sonar` n'est pas reconnu par ce projet.

---

## 🔧 Pipeline Jenkins (CI/CD)

Le fichier `Jenkinsfile` à la racine du dépôt définit le pipeline :

```
Checkout → Build → Test → SonarQube → Docker Build → Docker Push → Deploy
```

| Étape | Action |
|---|---|
| **Checkout** | Récupère le code depuis GitHub |
| **Build** | `./mvnw clean package -DskipTests` dans `backend/` |
| **Test** | `./mvnw test` + publication des rapports JUnit |
| **SonarQube** | Analyse de qualité du code |
| **Docker Build** | Construit les images Docker (backend `barabk/5erp-bi3_devops_project:latest` et frontend) |
| **Docker Push** | Publie les images sur Docker Hub |
| **Deploy** | `docker compose up -d --build --force-recreate` |

### Configuration Jenkins requise

**Plugins :** Pipeline, Git, GitHub, SonarQube Scanner, Docker Pipeline, JUnit.

**Credentials** (*Manage Jenkins → Credentials*) :

| ID | Type | Contenu |
|---|---|---|
| `dockerhub-creds` | Username with password | Utilisateur Docker Hub + **token en lecture/écriture** |
| `sonar-token` | Secret text | Token SonarQube |

**Droits Docker :** l'utilisateur `jenkins` doit appartenir au groupe `docker` :

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins docker ps      # doit fonctionner sans erreur
```

### Créer le job

*New Item → Pipeline → Pipeline script from SCM → Git* → URL du dépôt → branche `*/main` → Script Path `Jenkinsfile` → **Build Now**.

---

## 🐳 Docker et Docker Compose

### Image du backend (`backend/Dockerfile`)

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

### Image du frontend (`frontend/Dockerfile`)

Build multi-étapes : compilation Angular avec Node, puis service des fichiers statiques par Nginx.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
```

### Déploiement avec Docker Compose

`docker-compose.yml` démarre l'application, sa base de données et la supervision :

| Service | Conteneur | Port hôte | Rôle |
|---|---|---|---|
| `app` | `gp-app` | **8081** | API Spring Boot |
| `mysql` | `gp-mysql` | (interne) | Base de données MySQL 8 |
| `frontend` | `gp-frontend` | **4200** (→ 80) | Interface Angular servie par Nginx |
| `prometheus` | `gp-prometheus` | **9090** | Collecte des métriques |
| `grafana` | `gp-grafana` | **3000** | Visualisation |

Points importants :
- L'application joint MySQL via le **nom de service** `mysql` (et non `localhost`).
- `app` attend que MySQL soit prêt grâce à un `healthcheck` + `depends_on: condition: service_healthy`.
- Le nom du projet Compose est fixé (`name: gestion-projets`) pour éviter les conflits de conteneurs entre un lancement manuel et un lancement par Jenkins.

Lancer manuellement :

```bash
cd backend && ./mvnw clean package -DskipTests && cd ..
docker build -t barabk/5erp-bi3_devops_project:latest backend
docker compose up -d --build
docker ps
```

L'interface web est ensuite disponible sur **http://localhost:4200** et l'API sur **http://localhost:8081**.

Récupérer l'image publiée :

```bash
docker pull barabk/5erp-bi3_devops_project:latest
```

---

## 📊 Monitoring : Prometheus et Grafana

### Exposition des métriques

Le backend utilise **Spring Boot Actuator** et **Micrometer** (registre Prometheus) :

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <scope>runtime</scope>
</dependency>
```

Les métriques sont disponibles sur **http://localhost:8081/actuator/prometheus**.

### Prometheus (`prometheus.yml`)

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: 'spring-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['app:8080']
```

Vérification : **http://localhost:9090/targets** → la cible `spring-app` doit être **UP**.

### Grafana

1. Ouvrir **http://localhost:3000** (identifiants par défaut `admin` / `admin`, à changer).
2. *Connections → Data sources → Add → Prometheus* → URL `http://prometheus:9090`.
3. *Dashboards → Import* → ID **4701** (JVM Micrometer).

---

## 🩺 Dépannage

| Problème | Solution |
|---|---|
| `permission denied` sur `docker.sock` dans Jenkins | `sudo usermod -aG docker jenkins` puis redémarrer Jenkins |
| `No plugin found for prefix 'sonar'` | Utiliser le nom complet `org.sonarsource.scanner.maven:sonar-maven-plugin:<version>:sonar` |
| `access token has insufficient scopes` au push | Créer un token Docker Hub avec la permission **Read & Write** et mettre à jour `dockerhub-creds` |
| `container name "/gp-mysql" is already in use` | `docker rm -f gp-mysql gp-app`, et garder `name: gestion-projets` dans `docker-compose.yml` |
| Le test Maven échoue (connexion BD) | Démarrer MySQL : `docker start mysql-db` |
| Port 8080 déjà utilisé | Jenkins utilise 8080 ; l'application tourne sur **8081** |
| SonarQube ne démarre pas | `sudo sysctl -w vm.max_map_count=262144` |
| Le frontend n'affiche pas de données | Vérifier l'URL de l'API dans les services Angular (`http://localhost:8081`) et la configuration CORS du backend |
| `gp-app` redémarre en boucle | `docker logs gp-app --tail 50` ; essayer `docker compose restart app` |

---

## 🛠️ Stack technique

| Couche | Technologie |
|---|---|
| Backend | Spring Boot 4.1.0, Spring Data JPA, Spring Web MVC, Actuator, Micrometer Prometheus |
| Base de données | MySQL 8 |
| ORM | Hibernate |
| Utilitaires | Lombok |
| Frontend | Angular 22 (Standalone Components), TypeScript, Nginx |
| HTTP Client | Angular HttpClient |
| Build backend | Apache Maven (Maven Wrapper) |
| Build frontend | npm / Angular CLI |
| Versionnement | Git / GitHub |
| CI/CD | Jenkins |
| Qualité du code | SonarQube |
| Conteneurisation | Docker, Docker Compose, Docker Hub |
| Monitoring | Spring Boot Actuator, Micrometer, Prometheus, Grafana |
| Environnement | Ubuntu 22.04 sur WSL 2 |

---

## 🔮 Améliorations à venir

- [ ] Déploiement sur Kubernetes (Minikube) : Deployments et Services pour Spring, MySQL, Angular, Prometheus, Grafana
- [ ] Webhook GitHub (avec ngrok) pour déclencher le pipeline à chaque `push`
- [ ] Notifications par e-mail dans Jenkins (succès / échec)
- [ ] Couverture de code avec JaCoCo dans SonarQube
- [ ] Infrastructure as Code : Terraform (conteneurs Docker) et Ansible (configuration)

---

## 👤 Auteur

**ESPRIT — UP ASI**
