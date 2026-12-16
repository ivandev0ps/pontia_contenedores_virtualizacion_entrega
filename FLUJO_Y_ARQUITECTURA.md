# Flujo y arquitectura del proyecto

Para esta entrega levanté dos servicios con Docker Compose: Airflow y
PostgreSQL. Airflow es el orquestador; desde su interfaz ejecuto manualmente el
DAG `etl_productos`. PostgreSQL tiene dos bases de datos: `airflow`, que guarda
los metadatos de Airflow, y `datos`, donde se guardan los resultados del ETL.
Airflow espera a que PostgreSQL esté listo antes de arrancar.

El DAG tiene tres tareas que se ejecutan en este orden: `extraer`,
`transformar` y `cargar`. Primero, `extraer` lee el archivo
`/opt/airflow/data/productos.csv`. Luego, `transformar` quita los espacios de
los nombres, los pone en mayúsculas y calcula el precio con IVA multiplicando
el precio por 1,21. Por último, `cargar` crea la tabla `productos` si no existe
y guarda allí los resultados. Como el DAG no tiene una ejecución programada,
lo inicio desde la interfaz de Airflow. Si lo ejecuto otra vez, se añaden
nuevas filas a la tabla.

Las carpetas `dags` y `data` se montan en el contenedor de Airflow como bind
mounts de solo lectura. Así, Airflow puede acceder a los archivos del proyecto.
PostgreSQL tiene su propio volumen nombrado, `postgres_data`, donde guarda sus
datos. Este volumen se conserva al ejecutar `docker compose down`; si se usa
`docker compose down -v`, se elimina.

Para la prueba en Minikube construí una imagen de Airflow que incluye el DAG y
el CSV. El manifiesto crea un Deployment con una réplica de Airflow, pero no
despliega PostgreSQL. Kubernetes consulta `/api/v2/monitor/health` en el
puerto 8080 para comprobar que el Pod está listo. Con `port-forward` accedo a
la interfaz desde el puerto local 8083. En Minikube comprobé que Airflow
arranca y muestra el DAG; la ejecución del ETL se hace en Docker Compose.
