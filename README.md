docker run --rm --name prometheus -p 9090:9090 -v ${pwd}/pm.yaml:/etc/prometheus/prometheus.yml prom/prometheus


docker run --rm --name grafana -p 3000:3000  grafana/grafana


docker docker run --rm --name keycloak-postgres -e POSTGRES_DB=keycloak -e POSTGRES_USER=keycloak -e POSTGRES_PASSWORD=password -p 5432:5432 postgres:15


docker run --rm --name keycloak-postgres -e POSTGRES_DB=keycloak -e POSTGRES_USER=keycloak -e POSTGRES_PASSWORD=password -p 5432:5432 postgres:15