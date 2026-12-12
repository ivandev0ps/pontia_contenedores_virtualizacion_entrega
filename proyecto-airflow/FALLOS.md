# Fallos y diagnóstico

| Síntoma | Diagnóstico: comando/log | Causa | Solución aplicada | Verificación |
|---|---|---|---|---|
| La tarea `cargar` falló con `connection refused` al conectar con `localhost:5432`. | Log de la tarea `cargar`: `OperationalError` al conectar a `localhost` por IPv4 e IPv6. | Desde el contenedor de Airflow, `localhost` apunta al propio contenedor, no al servicio PostgreSQL. | Se cambió `ETL_DB_HOST` a `postgres` en `.env` y `.env.example`, y el valor predeterminado de Compose se corrigió a `postgres`. Se recreó Airflow con `docker compose up -d airflow`. | Una ejecución posterior terminó con `extraer`, `transformar` y `cargar` exitosas; la consulta devolvió las filas esperadas. |
| La consulta indicó `relation "productos" does not exist`. | `docker compose exec postgres psql -U airflow -d datos -c "SELECT * FROM productos ORDER BY id;"`; `\l` confirmó que `datos` sí existe. | La carga anterior había fallado antes de crear la tabla. No era un problema del CSV ni de la base `datos`. | Se corrigió el host de conexión y se volvió a ejecutar el DAG. La tarea `cargar` crea la tabla `productos` si todavía no existe. | La consulta mostró las tres filas transformadas; después de una segunda ejecución mostró seis. Las seis siguieron disponibles tras `docker compose down` y `docker compose up -d`. |
| No se pudieron listar los archivos de la imagen. | El primer intento devolvió `unknown flag: --run`; los siguientes intentaron descargar `airflow:latest` y recibieron `pull access denied`. | Se escribió `--run` en vez de `--rm`. En los intentos siguientes, `airflow` quedó en la posición del nombre de imagen, antes de `airflow-etl:1.0`. | Usar `docker run --rm --entrypoint ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv`. | El comando corregido listó las rutas del DAG y del CSV dentro de la imagen. |

Registra el fallo real que encuentres en la configuración inicial y cualquier
otro problema relevante. Si algo funciona a la primera, documenta esa
comprobación en `COMANDOS.md`; no inventes errores.
