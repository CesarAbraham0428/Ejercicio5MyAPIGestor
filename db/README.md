# Base de datos (PostgreSQL en Docker)
Copia `.env.example` a `.env` y ejecuta desde esta carpeta:

    docker compose up -d

`init/01-schema.sql` se carga solo la primera vez. Para recargarlo: `docker compose down -v && docker compose up -d`.
Pipeline: `Jenkinsfile.db` en la raiz del repo.
