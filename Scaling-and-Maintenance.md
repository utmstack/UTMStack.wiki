# Scaling & Maintenance

Guidelines for scaling your UTMStack deployment and managing system upgrades.

## Scaling Strategy

UTMStack supports both vertical and horizontal scaling.

### Horizontal Scaling (Recommended)
UTMStack leverages **Docker Swarm** for seamless horizontal expansion.

1. **Add Nodes**: Join new worker nodes to the Docker Swarm cluster.
2. **OpenSearch Distribution**: Add new OpenSearch nodes with appropriate node affinity settings to distribute data and search load.
3. **Auto-scaling**: The EventProcessor and its plugins will automatically distribute across available nodes to balance processing.

### Vertical Scaling
If you cannot add more nodes, increase the resources on existing ones.
- **CPU**: Essential for high EPS (Events Per Second) environments.
- **Memory**: Critical for OpenSearch indexing performance and rule caching.
- **Fast Storage**: Use NVMe or SSDs to avoid I/O wait during high-volume data writes.

## System Maintenance

### Automated Upgrades
UTMStack manages updates through its built-in installer:
- **Compatibility**: Automatically checks version requirements.
- **Index Migration**: Handles OpenSearch schema updates when necessary.
- **Rolling Updates**: Restarts services sequentially to maintain availability.

### Scaling the Ingest Queue
UTMStack uses an internal, distributed architecture to handle traffic spikes. Unlike older systems, it does not require external message brokers (Kafka/RabbitMQ), reducing complexity and infrastructure overhead.

## Monitoring Health
- **Prometheus/Grafana**: Use the built-in dashboards to monitor EventProcessor latency, Dropped Events, and OpenSearch health.
- **Alert Probes**: Set up internal rules to alert if the event ingest rate drops to zero unexpectedly.
