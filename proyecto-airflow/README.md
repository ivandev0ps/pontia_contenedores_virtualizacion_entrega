# Instrucciones

## Clonar el repositorio

Repositorio: https://github.com/ivandev0ps/pontia_contenedores_virtualizacion_entrega

```bash
git clone https://github.com/ivandev0ps/pontia_contenedores_virtualizacion_entrega.git
cd pontia_contenedores_virtualizacion_entrega/proyecto-airflow
```

## Preparar el entorno local

Crea `.env` a partir de la plantilla. En Linux o macOS:

```bash
cp .env.example .env
```

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Establece en `.env` una contraseña local de prueba. No compartas ni subas ese
archivo.

## Arrancar Airflow y ejecutar la ETL

Valida la configuración e inicia los servicios:

```bash
docker compose config -q
docker compose up -d
docker compose ps
```

Abre [http://localhost:8082](http://localhost:8082) y ejecuta manualmente el
DAG `etl_productos`.

Consulta los resultados en PostgreSQL:

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

Para comprobar la persistencia, detén y vuelve a iniciar Compose, y repite la
consulta:

```bash
docker compose down
docker compose up -d
```

`docker compose down` conserva los datos. No uses `docker compose down -v`
hasta que ya no necesites el volumen ni la evidencia de persistencia.

## Construir y comprobar la imagen

Desde la raíz de `proyecto-airflow`, construye la imagen y comprueba que
contiene el DAG y el CSV:

```bash
docker build -t airflow-etl:1.0 .
docker run --rm --entrypoint ls airflow-etl:1.0 \
  /opt/airflow/dags/etl_productos.py \
  /opt/airflow/data/productos.csv
```

## Desplegar Airflow en Minikube

Inicia Minikube, carga la imagen y aplica el Deployment:

```bash
minikube start --driver=docker
minikube image load airflow-etl:1.0
kubectl --context=minikube apply -f k8s/airflow-deployment.yaml
kubectl --context=minikube rollout status deployment/airflow-etl --timeout=180s
kubectl --context=minikube get deployment airflow-etl
```

Cuando `READY` muestre `1/1`, abre el acceso temporal:

```bash
kubectl --context=minikube port-forward deployment/airflow-etl 8083:8080
```

Visita [http://localhost:8083](http://localhost:8083) y comprueba que aparece
`etl_productos`. No ejecutes el DAG en Kubernetes; la ETL se ejecuta en
Compose. Al terminar, detén `port-forward` con `Ctrl+C` y elimina el Deployment:

```bash
kubectl --context=minikube delete -f k8s/airflow-deployment.yaml
```
