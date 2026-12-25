---
author: Antoine Rey
categories:
  - experience-report
thumbnail: logo-grafana.svg
featureImage: 2019-03-Dashboard-Grafana-dockerisé-grafana.png
featureImageAlt: 2019-03 - Dockerized Grafana dashboard - grafana
usePageBundles: true
date: "2019-03-28T17:27:32+00:00"
toc: true
summary: |-
  Just like SLF4J for logs, **[Micrometer](https://micrometer.io/)** is the **metrics export facade** used by Spring Boot and its Actuators.
  Micrometer supports a dozen monitoring systems: Datadog, Netflix Atlas, New Relic, JMX, CloudWatch, InfluxDB and Prometheus.

  I recently continued the work started by Kevin Crawley to integrate **Prometheus** and **Grafana**
  into the microservices version of Spring Petclinic.
  Suggested by Maciej Szarliński, the idea was to replace **Micrometer** counters such as `registry.counter("create.visit").increment()`
  with the [@Timed annotation.](https://micrometer.io/docs/concepts)

  I took advantage of this change to improve Grafana's **Docker** packaging and make it easier to access.
  To open the custom dashboard showing how the number of pets and owners changes over time, all you need now is a `docker-compose up`
  followed by a click on the [dashboard URL](http://localhost:3000/d/69JXeR0iw/spring-petclinic-metrics).<br>**This post presents the Docker and Grafana configurations I put in place**.
  [![Spring Petclinic Metrics Grafana dashboard](/2019/03/dashboard-grafana-docker/2019-03-Dashboard-Grafana-dockerisé-grafana.png)](/2019/03/dashboard-grafana-docker/2019-03-Dashboard-Grafana-dockerisé-grafana.png)
tags:
  - docker
  - grafana
  - microservices
  - prometheus
title: Dockerized Grafana dashboard
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2019/03/dockerized-grafana-dashboard/

---
Just like SLF4J for logs, **[Micrometer](https://micrometer.io/)** is the **metrics export facade** used by Spring Boot and its Actuators.
Micrometer supports a dozen monitoring systems: Datadog, Netflix Atlas, New Relic, JMX, CloudWatch, InfluxDB and Prometheus.

I recently continued the work started by Kevin Crawley to integrate **Prometheus** and **Grafana**
into the microservices version of Spring Petclinic.
Suggested by Maciej Szarliński, the idea was to replace **Micrometer** counters such as `registry.counter("create.visit").increment()`
with the [@Timed annotation.](https://micrometer.io/docs/concepts)

I took advantage of this change to improve Grafana's **Docker** packaging and make it easier to access.
To open the custom dashboard showing how the number of pets and owners changes over time, all you need now is a `docker-compose up`
followed by a click on the [dashboard URL](http://localhost:3000/d/69JXeR0iw/spring-petclinic-metrics).  
**This post presents the Docker and Grafana configurations I put in place**.

## Docker compose

The [`docker-compose.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker-compose.yml)
of Spring Petclinic Microservices is fairly simple: it points to 2 custom Dockerfiles, one for Grafana and one for Prometheus.

There is no need for Docker volumes.  
Note that Prometheus port 9090 is mapped to port 9091, because port 9090 was already taken by Spring Boot Admin.

```yaml
grafana-server:
  build: ./docker/grafana
  container_name: grafana-server
  mem_limit: 256M
  ports:
  - 3000:3000

prometheus-server:
  build: ./docker/prometheus
  container_name: prometheus-server
  mem_limit: 256M
  ports:
  - 9091:9090
```

## Prometheus Dockerfile

Prometheus is a monitoring tool responsible for collecting and storing metrics (in our case study, from Spring Boot actuators).
The metrics are stored in a [Time Series database](https://prometheus.io/docs/prometheus/latest/storage/).
Prometheus of course provides an [HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/) to query these metrics
and create nice dashboards in tools such as [Grafana](http://www.grafana.org/) or [WaveFront](https://www.wavefront.com/).

Set up by Kevin Crawley, the Prometheus Docker image
[docker/prometheus/Dockerfile](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/prometheus/Dockerfile)
customizes [the official Prometheus 2.4.2 image](https://hub.docker.com/r/prom/prometheus) by adding the
[`prometheus.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/prometheus/prometheus.yml)
file to the /etc/prometheus configuration directory:

```dockerfile
FROM prom/prometheus:v2.4.2
ADD prometheus.yml /etc/prometheus/
```

The [`prometheus.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/prometheus/prometheus.yml)
configuration file specifies which Spring Boot actuators Prometheus must poll periodically to retrieve the metrics and keep their history.
Funnily enough, Prometheus monitors itself.

```yaml
# my global config
global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
- job_name: prometheus
  static_configs:
  - targets: ['localhost:9090']

- job_name: api-gateway
  metrics_path: /actuator/prometheus
  static_configs:
  - targets: ['api-gateway:8080']

- job_name: customers-service
  metrics_path: /actuator/prometheus
  static_configs:
  - targets: ['customers-service:8081']

- job_name: visits-service
  metrics_path: /actuator/prometheus
  static_configs:
  - targets: ['visits-service:8082']

- job_name: vets-service
  metrics_path: /actuator/prometheus
  static_configs:
  - targets: ['vets-service:8083']
```

The metrics prefixed with `petclinic_` are available from the Prometheus web interface [http://localhost:9091/](http://localhost:9091/):

![Prometheus UI](2019-03-Dashboard-Grafana-dockerisé-prometheus.png)

In the example above, the petclinic\_pet\_seconds\_count metric counts the number of different calls to the
[PetResource](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-customers-service/src/main/java/org/springframework/samples/petclinic/customers/web/PetResource.java)
REST controller:

- The GET on /petTypes to list the pet types
- The POST on /owners/{ownerId}/pets to add a pet to an owner

## Grafana Dockerfile

Handy as it is, the metrics UI provided by Prometheus does not let you build nice dashboards.
That is why [the authors of Prometheus recommend using Grafana](https://prometheus.io/docs/visualization/grafana/).

The Grafana [Dockerfile](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/grafana/Dockerfile)
is based on the official Grafana 5.2.4 image, to which it adds 2 directories, /provisioning and /dashboards,
and the grafana.ini configuration file:

```dockerfile
FROM grafana/grafana:5.2.4
ADD ./provisioning /etc/grafana/provisioning
ADD ./grafana.ini /etc/grafana/grafana.ini
ADD ./dashboards /var/lib/grafana/dashboards
```

The Grafana image ships with a grafana.ini file in which all the options are commented out with their default values.
To customize it, I referred to the [documentation](http://docs.grafana.org/installation/configuration/):

1. Specify the directory containing the files used to preconfigure Grafana with the Prometheus data source and the Petclinic dashboard
1. Disable authentication, so that an unauthenticated user can view the _Spring Petclinic Metrics_ dashboard

In the end, here is what the
[grafana.ini](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/grafana/grafana.ini)
configuration file looks like:

```ini
##################### Spring Petclinic Microservices Grafana Configuration #####################

#################################### Paths ####################################
[paths]
# folder that contains provisioning config files that grafana will apply on startup and while running.
provisioning = /etc/grafana/provisioning

#################################### Anonymous Auth ##########################
# Anonymous authentication has been enabled in the Petclinic sample with Admin role
# Do not do that in Production environment
[auth.anonymous]
# enable anonymous access
enabled = true

# specify organization name that should be used for unauthenticated users
org_name = Main Org.

# specify role for unauthenticated users
org_role = Admin
```

The Prometheus data source preconfiguration file
[provisioning/datasources/all.yml](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/grafana/provisioning/datasources/all.yml)
references the Prometheus URL with its Docker-internal port:

```yaml
apiVersion: 1

datasources:
- name: Prometheus
  type: prometheus
  access: proxy
  orgId: 1
  url: http://prometheus-server:9090
  isDefault: true
  version: 1
  editable: true
```

The dashboard preconfiguration file
[`provisioning/dashboards/all.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/grafana/provisioning/dashboards/all.yml)
references the **/** var **/** lib **/** grafana **/** dashboards directory, into which the configuration file
of the Spring Petclinic Metrics dashboard,
[`grafana-petclinic-dashboard.json`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/grafana/dashboards/grafana-petclinic-dashboard.json),
was copied (see the Dockerfile):

```yaml
apiVersion: 1

providers:
- name: 'default'
  orgId: 1
  folder: ''
  type: file
  disableDeletion: false
  updateIntervalSeconds: 10
  options:
    path: /var/lib/grafana/dashboards
```

The configuration file of the _Spring Petclinic Metrics_ dashboard,
[`grafana-petclinic-dashboard.json`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/grafana/dashboards/grafana-petclinic-dashboard.json),
relies both on the custom metrics prefixed with `petclinic_` and on the metrics generated natively by Spring Boot.

Excerpt using the **http\_server\_requests\_seconds\_sum** metric:

```json
"expr": "sum(rate(http_server_requests_seconds_sum{status!~\"5..\"}[1m]))/sum(rate(http_server_requests_seconds_count{ status!~\"5..\"}[1m]))",
"format": "time_series",
"intervalFactor": 1,
"legendFormat": "HTTP - AVG",
"refId": "A"
```

Excerpt using the **petclinic\_owner\_seconds\_count** metric:

```json
"expr": "sum(petclinic_owner_seconds_count{method=\"POST\", status=\"201\"})",
"format": "time_series",
"instant": false,
"intervalFactor": 1,
"legendFormat": "owner create",
"refId": "A"
```

## Conclusion

This article has shown how to build a Grafana Docker image for your demos.

When Grafana starts, the Prometheus data source is preconfigured.
The _Spring Petclinic Metrics_ dashboard uses this data source to retrieve the Spring Boot and Petclinic metrics recorded by Prometheus.  
Access to the dashboard is public. The URL is known:
[http://localhost:3000/d/69JXeR0iw/spring-petclinic-metrics](http://localhost:3000/d/69JXeR0iw/spring-petclinic-metrics)

The instructions for starting the Docker images can be found in the
[README.md](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/README.md) of the
[spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) GitHub repo.

Resources:

- [Micrometer concepts](https://micrometer.io/docs/concepts) (Micrometer website)
- [Grafana support for Prometheus](https://prometheus.io/docs/visualization/grafana/) (official Prometheus documentation)
- [Découverte de l'outil de supervision Prometheus](https://linuxfr.org/news/decouverte-de-l-outil-de-supervision-prometheus#d%C3%A9couverte-de-prometheus-principe-de-fonctionnement)
  (Introducing the Prometheus monitoring tool, Linuxfr.org)
- [Monitoring using Spring Boot 2, Prometheus and Grafana](https://dzone.com/articles/monitoring-using-spring-boot-2-prometheus-and-graf) (DZone)
