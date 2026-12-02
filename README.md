# Ejercicio5MyAPIGestor — API REST y base de datos del Gestor de Proyectos

Microservicio **backend** del sistema Gestor de Proyectos. Es una API REST con **Spring Boot 2.7.17**, **Spring Data JPA** y **PostgreSQL** (Java 21) que gestiona usuarios, proyectos, tareas, asignaciones y comentarios. Es consumida por el frontend [Ejercicio5Cliente](https://github.com/CesarAbraham0428/Ejercicio5Cliente). La infraestructura y el despliegue en AWS están en [ejercicio5Infraestructura](https://github.com/CesarAbraham0428/ejercicio5Infraestructura).

La base de datos corre en un contenedor Docker y su esquema vive en la carpeta [`db/`](db/) de este mismo repositorio.

## Base de datos (PostgreSQL en Docker)

```bash
cd db
cp .env.example .env     # define DB_PASSWORD
docker compose up -d
```

- Contenedor `gestor-postgres`, publicado en el puerto **5433** del equipo.
- El esquema y los datos iniciales ([`db/init/01-schema.sql`](db/init/01-schema.sql)) se cargan solos la primera vez, **solo cuando la carpeta de datos está vacía**. Para recargarlos en local: `docker compose down -v && docker compose up -d`.
- En AWS, los datos de PostgreSQL están en un disco EBS aparte y sobreviven a los reemplazos de la instancia; el esquema inicial no se vuelve a ejecutar (ver el repo de infraestructura).
- Más detalles en [`db/README.md`](db/README.md).

## Ejecución de la API

```bash
cp .env.example .env     # DB_HOST, DB_PORT=5433, DB_NAME, DB_USERNAME, DB_PASSWORD
./mvnw spring-boot:run
```

La API queda en `http://localhost:8081`. La conexión a la base de datos se configura con las variables del archivo `.env` (no se versiona). Hibernate usa `ddl-auto=update` (`JPA_DDL_AUTO`): agrega lo que falte pero no recrea ni borra tablas.

## Pruebas y cobertura (JaCoCo)

76 pruebas JUnit, sin fallos: controladores, DTO y modelos.

```bash
./mvnw clean verify
```

El reporte HTML se genera en `target/site/jacoco/index.html`. En el CI se sube como *artifact* `reportes-pruebas-cobertura` de cada ejecución, y el CI falla si la cobertura de instrucciones baja del mínimo (`MIN_COVERAGE`, hoy 100 %).

![Reporte JaCoCo del backend](docs/img/jacoco-backend.png)

Cobertura del 100% en instrucciones (1,172), ramas (42), líneas (422) y métodos (176).

## Análisis de calidad (SonarQube Cloud)

El CI analiza el proyecto en SonarQube Cloud (SonarCloud) con `-Dsonar.qualitygate.wait=true`: si el *quality gate* falla, el job falla. Estado **Passed**: 0 incidencias de seguridad, fiabilidad y mantenibilidad, 100% de cobertura y 0.0% de duplicación. Los directorios `target`, `bin` y `node_modules` están excluidos del análisis (`sonar.exclusions`). La duplicación excluye `dto` y `modelo` (clases de datos con estructura repetitiva por diseño).

![Dashboard de SonarQube](docs/img/sonarqube.png)

*(Captura de una ejecución anterior con SonarQube local; el análisis vigente está en SonarQube Cloud.)*

## Seguridad (Semgrep)

El CI ejecuta Semgrep (SAST, reglas `p/java` y `p/owasp-top-ten`, con `--error`) y sube su reporte como *artifact* `reporte-semgrep`. Los reportes versionados tienen **0 hallazgos**:

- [Reporte de Semgrep de la API](reporte/semgrep.json)
- [Reporte de Semgrep de la base de datos](db/reporte/semgrep.json)

En el CI aparecieron 7 hallazgos: 6 por acciones de GitHub referenciadas por etiqueta (ahora fijadas a *commit SHA*) y 1 por Actuator (`health,prometheus`), justificado con `nosemgrep` porque va en un puerto aparte (8091) que no se publica ni se abre en el firewall.

## Observabilidad

- **Métricas:** Actuator + Micrometer exponen `health` y `prometheus` en el puerto aparte **8091** (no se publica ni se abre en el firewall); Prometheus las consulta cada 15 s. Los histogramas de `http.server.requests` permiten calcular la latencia p95.
- **Trazas:** la imagen incluye el agente OpenTelemetry (`/app/opentelemetry-javaagent.jar`, servicio `api`), inactivo hasta que `docker-compose.monitoring.yml` (repo de infraestructura) lo agrega a `JAVA_TOOL_OPTIONS`. Entonces envía las trazas a Alloy, que descarta `/actuator/*` y reenvía a Tempo.
- **Logs:** salen por la salida estándar; Alloy los recoge y los manda a Loki. Con el agente activo cada línea lleva `trace_id=<id>`. Hibernate escribe el SQL en el log (`JPA_SHOW_SQL`, por defecto `true`).

Dónde verlo en Grafana: README del repo de infraestructura.

## CI/CD (GitHub Actions)

Workflow en [`.github/workflows/ci.yml`](.github/workflows/ci.yml); se ejecuta en cada `push` a `main`, en pull requests y a mano.

| Job | Qué hace |
|---|---|
| `build-test` | `mvn verify` (Surefire + JaCoCo), verificación de cobertura mínima y análisis SonarQube Cloud con *quality gate* |
| `semgrep` | Escaneo SAST con Semgrep |
| `docker` | Construye la imagen (solo si pasan los dos anteriores) |
| `desplegar` | Solo en `main` y con los tres anteriores en verde: avisa al repo de infraestructura (`repository_dispatch`) para que ejecute el workflow **Desplegar** (`terraform apply`, actualización de la API por AWS SSM y prueba de carga con k6) |

Secretos necesarios en este repositorio (Settings → Secrets and variables → Actions):

- `SONAR_TOKEN`: token de SonarQube Cloud (sin él, el análisis se omite con un aviso). Las variables opcionales `SONAR_ORGANIZATION` y `SONAR_PROJECT_KEY` van en la pestaña *Variables*.
- `INFRA_DISPATCH_TOKEN`: token de grano fino con permiso *Contents: write* sobre `ejercicio5Infraestructura` (sin él, el job `desplegar` solo muestra una advertencia).

Cada despliegue disparado desde aquí actualiza **solo la API** en la misma instancia de AWS (por AWS SSM: `git pull`, `docker build` y `docker compose up -d --no-deps api`), sin reemplazarla: Grafana sigue disponible y el Cliente no se reinicia; los datos de la base de datos persisten. Las acciones del workflow están en versiones con Node 24, fijadas por SHA.
