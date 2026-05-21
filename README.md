# README - Dockeriser une application .NET avec MongoDB

## Présentation

Ce projet montre comment dockeriser une application ASP.NET Core (.NET 8) avec MongoDB en utilisant Docker et Docker Compose.

---

# Structure du projet

```txt
.
├── Dockerfile
├── docker-compose.yml
├── appsettings.json
└── ...
```

---

# Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build-env
WORKDIR /app

COPY *.csproj ./
RUN dotnet restore

COPY . ./
RUN dotnet publish -c Release -o out

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build-env /app/out .

EXPOSE 5035

ENTRYPOINT ["dotnet", "DotNetMongoCRUDApp.dll"]
```

## Explication rapide

| Instruction | Description |
|---|---|
| `FROM` | Utilise une image officielle .NET |
| `WORKDIR` | Définit le dossier de travail |
| `COPY` | Copie les fichiers du projet |
| `RUN dotnet restore` | Installe les dépendances |
| `RUN dotnet publish` | Compile l’application |
| `EXPOSE 5035` | Expose le port de l’application |
| `ENTRYPOINT` | Lance l’application au démarrage |

---

# Docker Compose

```yaml
services:
  mongodb:
    image: mongo:7.0
    container_name: mongodb

    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example

    ports:
      - "27017:27017"

    volumes:
      - mongo-data:/data/db

    healthcheck:
      test: "echo 'db.stats()' | mongosh --host localhost:27017 --authenticationDatabase admin -u root -p example || exit 1"
      interval: 10s
      retries: 5
      start_period: 30s
      timeout: 10s

  webapp:
    build: .
    container_name: dotnet-mongo-crud

    ports:
      - "8080:5035"

    depends_on:
      mongodb:
        condition: service_healthy

    environment:
      ASPNETCORE_ENVIRONMENT: Development
      MongoDB__ConnectionString: "mongodb://root:example@mongodb:27017"
      MongoDB__DatabaseName: "ProductDB"

    volumes:
      - ./appsettings.json:/app/appsettings.json

volumes:
  mongo-data:
```

---

# Explication rapide

## MongoDB

- Utilise l’image officielle MongoDB
- Expose le port `27017`
- Stocke les données dans un volume Docker
- Configure un utilisateur administrateur

## WebApp

- Construit l’image depuis le `Dockerfile`
- Expose l’application sur `http://localhost:8080`
- Utilise les variables d’environnement pour MongoDB

---

# Healthcheck

Le `healthcheck` permet de vérifier que MongoDB est prêt avant de démarrer l’application.

```yaml
healthcheck:
  test: "echo 'db.stats()' | mongosh ..."
```

Grâce à :

```yaml
depends_on:
  mongodb:
    condition: service_healthy
```

le conteneur `.NET` attend que MongoDB soit disponible avant de démarrer.

---

# Commandes utiles

## Construire et lancer

```bash
docker compose up --build
```

## Lancer en arrière-plan

```bash
docker compose up -d
```

## Voir les logs

```bash
docker compose logs -f
```

## Arrêter les conteneurs

```bash
docker compose down
```

---

# Accès à l’application

Application :

```txt
http://localhost:8080
```

MongoDB :

```txt
mongodb://root:example@localhost:27017
```

---

# Concepts appris

- Dockerfile
- Multi-stage build
- Docker Compose
- Variables d’environnement
- Volumes Docker
- Healthcheck
- Communication entre conteneurs
