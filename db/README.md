# Base de datos (PostgreSQL en Docker)
Copia `.env.example` a `.env` y ejecuta desde esta carpeta:

    docker compose up -d

`init/01-schema.sql` se carga solo la primera vez (cuando la carpeta de datos está vacía). Para recargarlo: `docker compose down -v && docker compose up -d`.
En AWS este mismo esquema se carga al crear la base, y los datos quedan en un disco EBS aparte que sobrevive a los reemplazos de la instancia (ver el repo `ejercicio5Infraestructura`).
El CI vigente es el de GitHub Actions (`.github/workflows/ci.yml` en la raíz del repo, ver el README principal); el pipeline de Jenkins anterior (`Jenkinsfile.db`) ya no existe.
