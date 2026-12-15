# Application monitoring

Actuator exposes Micrometer metrics at /actuator/prometheus. Prometheus reads them every five seconds from host.docker.internal:8080. Grafana queries http://prometheus:9090 on the Compose network.

The dashboard shows JVM memory in bytes, process CPU usage, HTTP requests per second and live JVM threads. Repeated requests make changes in traffic easier to see.

An empty Basic Auth header caused a 401 even on the public ping route. Sending the request without an Authorization header returned 200. The same check confirmed that the Prometheus endpoint works without credentials.

Start MySQL and AutoLoc, then run docker compose up -d from the project folder. Check http://localhost:9090/targets and open http://localhost:3000/d/autoloc. The dashboard uses the last five minutes. Stop the containers with docker compose down.
