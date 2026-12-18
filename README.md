# Campus Eats | AI316B Set B

Tarun Singh · 202401100400198 · CSE AIML

Angular runs behind Nginx. Requests to /api/ reach Spring Boot at backend:8080. MySQL uses mysql:3306 and a 1 GiB PVC. The starter menu is held in memory and demo orders return an acknowledgement. They do not write order rows to MySQL.

## Build and publish

Use Docker, Minikube, kubectl, Bash, OpenSSL and jq. Run from the fork root. The published images are [frontend](https://hub.docker.com/r/tarunsingh13/food-frontend) and [backend](https://hub.docker.com/r/tarunsingh13/food-backend). To publish your own builds, change the Docker Hub account in the commands and manifests.

```bash
docker login
for app in backend frontend; do
  image="tarunsingh13/food-$app:1.0.0"
  docker build -t "$image" "./$app" && docker push "$image"
done
```

## Deploy on a fresh cluster or namespace

Reuse the existing Secret for an initialized database. Never commit rendered credentials. The empty Ingress starter is unused because the frontend uses NodePort 30081.

```bash
minikube -p ssed-mock start --driver=docker
kubectl config use-context ssed-mock
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
if ! kubectl get secret mysql-secret -n food-ordering >/dev/null; then
  export MYSQL_PASSWORD=$(openssl rand -hex 16)
  export MYSQL_ROOT_PASSWORD=$(openssl rand -hex 16)
  sed -e "s|\${MYSQL_PASSWORD}|$MYSQL_PASSWORD|g" -e "s|\${MYSQL_ROOT_PASSWORD}|$MYSQL_ROOT_PASSWORD|g" k8s/02-secret.yaml | kubectl create -f -
  unset MYSQL_PASSWORD MYSQL_ROOT_PASSWORD
fi
for file in k8s/{03,04,05,06,08,09,10,11}-*.yaml; do kubectl apply -f "$file"; done
kubectl get pods,svc,pvc -n food-ordering
```

If registry pulls are unavailable, load locally built images with `minikube -p ssed-mock image load tarunsingh13/food-backend:1.0.0` and repeat for food-frontend. Wait for all five Pods to be ready and mysql-pvc to be Bound.

## Local access and tests

Keep the forwarding shell open. Restart forwarding after a Pod replacement.

```bash
kubectl -n food-ordering port-forward svc/frontend 8084:80 &
kubectl -n food-ordering port-forward svc/prometheus 9091:9090 &
kubectl -n food-ordering port-forward svc/grafana 3002:3000 &
sleep 4
curl -fsS http://localhost:8084/api/menu
curl -fsS -H 'Content-Type: application/json' -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}' http://localhost:8084/api/orders
curl -fsS http://localhost:8084/actuator/prometheus | grep '^http_server_requests_seconds_bucket' | head
```

Open [Campus Eats](http://localhost:8084) and click Place demo order. Check the FOOD- identifier. The backend probes use /health on port 8080.

## Monitoring

Prometheus scrapes backend.food-ordering.svc.cluster.local:8080/actuator/prometheus every 5 seconds. Check [targets](http://localhost:9091/targets) for food-ordering-spring UP. The mounted configuration is k8s/08-prometheus-config.yaml generated from prometheus/prometheus.yml. Spring histogram buckets are enabled through SPRING_APPLICATION_JSON.

In [Grafana](http://localhost:3002), use the provisioned Prometheus data source at http://prometheus:9090. Import grafana/dashboard-export.json through Dashboards > New > Import. The dashboard is named Food Ordering Application Performance. Grafana storage is ephemeral, so retain exports.

Run each expression in [Prometheus](http://localhost:9091/query).

```promql
sum(rate(http_server_requests_seconds_count[5m]))
```
Average requests per second over five minutes, including health and scrape traffic.

```promql
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
```
Estimated response time in seconds below which 95% of requests completed.

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)
```
Server errors per second. The fallback shows zero when the error series is absent. Check target health separately. The fourth panel uses up for backend scrape availability. Pod readiness was checked with kubectl because kube-state-metrics was not configured.

## Grafana alert

Create Food Ordering High P95 Latency in Food Ordering / food-monitoring. Use Prometheus Code mode and the following query.

```promql
(histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m]))) and (sum(increase(http_server_requests_seconds_count[5m])) >= 10)) or vector(0)
```
Evaluate every 30 seconds with a threshold above 1 second for 2 minutes. The minimum of 10 measured requests in five minutes suppresses low-traffic alerts. For a controlled test, temporarily use vector(1.5), keep the same threshold and duration, observe Pending then Firing and restore the real query. The simulation tests rule timing without inducing backend latency. Export the restored rule from Grafana Alerting. See Campus-Eats.pdf for exam evidence.
