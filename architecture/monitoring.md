# Monitoring

Implemented
- Prometheus, Grafana, and Alertmanager manifests live in the `monitoring/` folder.
- Prometheus scrapes Kubernetes endpoints and application metrics.
- Example alerts and Grafana dashboards are provided.

How to deploy

```bash
kubectl apply -f monitoring/
# verify
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

What to monitor (recommendations)
- Pod health and restarts
- CPU and memory usage
- Application-specific metrics (Spring Boot Actuator)
- Database availability and latency
- Alerting rules: high CPU/memory, pod crash loops, service unavailability

Integration tips
- Expose Grafana securely (ingress + TLS)
- Configure Alertmanager routes to your notification channels (email, Slack)
- Use recording rules and retention policies for Prometheus in production

## Monitoring Scope

Prometheus collects metrics from:

- Kubernetes nodes
- Kubernetes workloads
- Spring PetClinic application
- Cluster services

Grafana visualizes these metrics through dashboards, while Alertmanager handles alert routing and notifications.