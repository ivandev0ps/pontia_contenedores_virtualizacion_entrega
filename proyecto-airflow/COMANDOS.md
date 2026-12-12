# Comandos y resultados

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Preparación | `mv .env.example .env` | Crear la configuración local | Se creó `.env`; después se restauró la plantilla `.env.example`. |
| Validación | `docker compose config -1` | Validar la configuración de Compose | Falló porque se escribió `-1` (uno) en lugar de `-q`. |
| Validación | `docker compose config -q` | Validar la configuración de Compose | Terminó sin salida ni errores. |
| Arranque | `docker compose up -d` | Iniciar Airflow y PostgreSQL | Airflow se inició y PostgreSQL quedó `healthy`. |
| Estado | `docker compose ps` | Revisar el estado y los puertos | Airflow quedó `Up` en `127.0.0.1:8082`; PostgreSQL quedó `Up (healthy)`. |
| Logs | `docker compose logs --tail=100 airflow` | Revisar el arranque de Airflow | Se inicializó la base de metadatos; aparecieron advertencias de dependencias, sin errores de arranque en la salida compartida. |
| Ejecución ETL | Ejecutar manualmente `etl_productos` desde la interfaz de Airflow | Comprobar extracción, transformación y carga | La primera ejecución falló en `cargar` por conectarse a `localhost`; tras corregir `ETL_DB_HOST`, una ejecución terminó con las tres tareas exitosas. |
| Diagnóstico de datos | `docker compose exec postgres psql -U airflow -d datos -c "\l"` | Confirmar que existe la base `datos` | La base `datos` aparece en la lista. |
| Consulta inicial | `docker compose exec postgres psql -U airflow -d datos -c "SELECT * FROM productos ORDER BY id;"` | Consultar los resultados de la ETL | Antes de corregir y ejecutar correctamente la carga, PostgreSQL respondió que la relación `productos` no existía. |
| Aplicar configuración | `docker compose up -d airflow` | Recrear Airflow con el valor actualizado de `ETL_DB_HOST` | Airflow se recreó para recoger la configuración; después se volvió a ejecutar el DAG desde la interfaz. |
| Consulta de resultados | `docker compose exec postgres psql -U airflow -d datos -c "SELECT * FROM productos ORDER BY id;"` | Verificar filas y valores transformados | Se comprobaron `TECLADO` (24.20), `RATON` (12.10) y `PANTALLA` (121.00). |
| Segunda ejecución | Ejecutar manualmente `etl_productos` otra vez desde la interfaz de Airflow | Comprobar el efecto de repetir la carga | La ejecución terminó correctamente y añadió otras tres filas; la tabla quedó con seis filas. |
| Persistencia | `docker compose down` | Detener Compose sin eliminar el volumen | Se eliminaron los contenedores y la red; no se usó `-v`. |
| Persistencia | `docker compose up -d` | Volver a iniciar los servicios | PostgreSQL quedó `healthy` y Airflow se inició. |
| Persistencia | `docker compose exec postgres psql -U airflow -d datos -c "SELECT * FROM productos ORDER BY id;"` | Comprobar los datos tras reiniciar Compose | La tabla conservó las seis filas. |
| Imagen Docker | `docker build -t airflow-etl:1.0 .` | Construir la imagen personalizada desde el Dockerfile | La construcción terminó correctamente; ambas instrucciones `COPY` se ejecutaron y se creó `airflow-etl:1.0`. |
| Verificación de imagen | `docker run --run --entrypoint ls airflow ls airflow-etl:1.0 ...`; después `docker run --rm --entrypoint ls airflow ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv`; finalmente `docker run --rm --entrypoint ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv` | Listar el DAG y el CSV dentro de la imagen | Los primeros intentos fallaron por errores en las opciones y el orden de la imagen. El comando corregido listó las dos rutas dentro de `airflow-etl:1.0`. |
| Minikube | `minikube start --driver=docker` | Iniciar el clúster Kubernetes local | Minikube arrancó correctamente con Kubernetes v1.37.0 y configuró `kubectl` para usar el contexto `minikube`. |
| Minikube | Primero `minikube load airflow-etl:1.0`; después `minikube image load airflow-etl:1.0` | Cargar en Minikube la imagen local de Airflow | El primer intento devolvió `unknown command "load"`; el comando correcto terminó sin errores y el Deployment pudo arrancar con la imagen local. |
| Minikube | `kubectl --context=minikube apply -f k8s/airflow-deployment.yaml` | Crear el Deployment de Airflow desde el manifiesto | Kubernetes respondió `deployment.apps/airflow-etl created`. |
| Minikube | `kubectl --context=minikube rollout status deployment/airflow-etl --timeout=180s` | Esperar a que el Pod del Deployment esté listo | El rollout terminó correctamente: `deployment "airflow-etl" successfully rolled out`. |
| Minikube | `kubectl --context=minikube get deployment airflow-etl` | Comprobar réplicas y disponibilidad | `READY` mostró `1/1`; `UP-TO-DATE` y `AVAILABLE` también mostraron `1`. |
| Minikube | `kubectl --context=minikube port-forward deployment/airflow-etl 8083:8080` | Abrir temporalmente la interfaz de Airflow desde el clúster local | En `http://localhost:8083` se mostró el DAG `etl_productos`; no se ejecutó en Kubernetes. |
| Configuración local | Cambio de la contraseña de prueba | Usar una contraseña local distinta del valor de ejemplo | Contraseña actualizada; no se registra el valor. |
| Limpieza Compose | `docker compose down -v` | Detener Compose y eliminar el volumen de datos local tras guardar la evidencia | Se eliminaron los contenedores, la red y el volumen `proyecto-airflow_postgres_data`. |
| Limpieza Minikube | `kubectl --context=minikube delete -f k8s/airflow-deployment.yaml` | Eliminar el Deployment de la práctica | Kubernetes confirmó que `airflow-etl` fue eliminado del namespace `default`. |

Registra los comandos principales en orden. Incluye la ejecución del DAG, la
consulta a PostgreSQL, la prueba de persistencia, la construcción de la imagen
y la comprobación del Deployment. No pegues contraseñas ni tokens.
