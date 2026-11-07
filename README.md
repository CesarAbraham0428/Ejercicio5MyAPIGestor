# Ejercicio5MyAPIGestor — API REST y base de datos del Gestor de Proyectos

Microservicio **backend** del sistema Gestor de Proyectos. Es una API REST con **Spring Boot 2.7.17**, **Spring Data JPA** y **PostgreSQL** (Java 21) que gestiona usuarios, proyectos, tareas, asignaciones y comentarios. Es consumida por el frontend [Ejercicio5Cliente](https://github.com/CesarAbraham0428/Ejercicio5Cliente).

La base de datos corre en un contenedor Docker y vive en la carpeta [`db/`](db/) de este mismo repositorio.

## Base de datos (PostgreSQL en Docker)

```bash
cd db
cp .env.example .env     # define DB_PASSWORD
docker compose up -d
```

- Contenedor `gestor-postgres`, publicado en el puerto **5433** del equipo.
- El esquema y los datos iniciales ([`db/init/01-schema.sql`](db/init/01-schema.sql)) se cargan solos la primera vez. Para recargarlos: `docker compose down -v && docker compose up -d`.
- Más detalles en [`db/README.md`](db/README.md).

## Ejecución de la API

```bash
cp .env.example .env     # DB_HOST, DB_PORT=5433, DB_NAME, DB_USERNAME, DB_PASSWORD
./mvnw spring-boot:run
```

La API queda en `http://localhost:8081`. La conexión a la base de datos se configura con las variables del archivo `.env` (no se versiona).

## Pruebas y cobertura (JaCoCo)

76 pruebas JUnit, sin fallos: controladores, DTO y modelos.

```bash
./mvnw clean verify
```

El reporte HTML se genera en `target/site/jacoco/index.html` y el pipeline de Jenkins lo archiva como artefacto.

![Reporte JaCoCo del backend](docs/img/jacoco-backend.png)

Cobertura del 100% en instrucciones (1,172), ramas (42), líneas (422) y métodos (176).

## Análisis de calidad (SonarQube)

Proyecto en estado **Passed**: 0 incidencias de seguridad, fiabilidad y mantenibilidad, 100% de cobertura y 0.0% de duplicación. Los directorios `target`, `bin` y `node_modules` están excluidos del análisis (`sonar.exclusions`). La duplicación excluye `dto` y `modelo` (clases de datos con estructura repetitiva por diseño).

![Dashboard de SonarQube](docs/img/sonarqube.png)

## Seguridad (Semgrep)

Los pipelines ejecutan Semgrep (SAST) y archivan su reporte. Ambos reportes actuales tienen **0 hallazgos**:

- [Reporte de Semgrep de la API](reporte/semgrep.json)
- [Reporte de Semgrep de la base de datos](db/reporte/semgrep.json)

## Pipelines

Dos pipelines de Jenkins sobre este repositorio:

- **API:** checkout, build y pruebas con JaCoCo (Java 21 y Maven), análisis con SonarQube, escaneo con Semgrep y empaquetado.
- **Base de datos:** aplica el esquema en una base temporal (`dbgestor_ci`), valida tablas, secuencia y datos, y ejecuta Semgrep. La base temporal se elimina al terminar, sin tocar los datos reales.
