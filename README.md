# Cestovka API

REST API cestovní kanceláře (nabídka zájezdů, aktivity, rezervace). Semestrální projekt KIP/7VBAP, Univerzita Ostrava.

## Technologie

* Java 21, Spring Boot, Maven
* Spring Data JPA (Hibernate), MariaDB
* Spring Security s JWT (oauth2 resource server)
* Swagger UI (springdoc)

## Požadavky

* JDK 21
* Docker (pro databázi)

## Spuštění

1. Zkopíruj `.env.example` do `.env` a případně uprav hodnoty.
2. Spusť databázi:

```bash
docker compose up -d
```

3. Spusť aplikaci:

```bash
cd backend
./mvnw spring-boot:run
```

Na Windows použij `mvnw.cmd spring-boot:run` nebo spuštění přímo z IntelliJ.

Aplikace běží na `http://localhost:8080`, dokumentace API na `http://localhost:8080/swagger-ui.html`.

## Konfigurace

Hodnoty se čtou z proměnných prostředí. Pokud nejsou nastavené, použijí se výchozí hodnoty pro lokální vývoj z `application.properties`.

| Proměnná | Výchozí hodnota |
|---|---|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `3306` |
| `DB_NAME` | `cestovka` |
| `DB_USER` | `root` |
| `DB_PASSWORD` | `root` |
| `JWT_SECRET` | vývojové tajemství, v `.env` ho změň |

## Stav projektu

Rozpracováno. Průběžně přibývají entity, endpointy, zabezpečení a dokumentace.
