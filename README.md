# End-to-End DevOps Deployment and Monitoring

A personal portfolio website deployed on AWS EC2, first with Nginx and then as a Docker container. A second EC2 instance monitors the application server with Prometheus and Grafana.

![AWS EC2](https://img.shields.io/badge/AWS-EC2-orange) ![Docker](https://img.shields.io/badge/Docker-container-blue) ![Nginx](https://img.shields.io/badge/Nginx-web_server-green) ![Prometheus](https://img.shields.io/badge/Prometheus-metrics-red) ![Grafana](https://img.shields.io/badge/Grafana-dashboards-yellow)

## Architecture

```mermaid
flowchart LR
    GH[GitHub] --> B[Docker build] --> DH[Docker Hub]
    B --> C
    U[Visitor] -->|:8080| C
    subgraph portfolio-server
        C[Portfolio container]
        NE[Node Exporter :9100]
    end
    subgraph monitoring-server
        P[Prometheus :9090]
        G[Grafana :3000]
    end
    P -->|scrapes over private IP| NE
    G -->|queries| P
```

## Project Files

| File | Purpose |
|---|---|
| `index.html`, `style.css`, `script.js` | Portfolio website |
| `Dockerfile` | Builds the Nginx-based image |

## Implementation

### Phase 1: EC2 and Nginx

Launched an Ubuntu instance, `portfolio-server`, and hosted the site with Nginx.

```bash
sudo apt update && sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo cp index.html style.css script.js /var/www/html/
```

![Nginx installation](screenshots/01-nginx-install.png)

### Phase 2: Docker

Removed Nginx, installed Docker Engine, then built, pushed and ran the image.

```dockerfile
FROM nginx:latest
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
git clone https://github.com/Shaheenshoukath/End-to-End_DevOps_Deployment_and_Monitoring.git
cd End-to-End_DevOps_Deployment_and_Monitoring
docker build -t shaheen-portfolio:latest .
docker tag shaheen-portfolio:latest shaheenshoukath/shaheen-portfolio:latest
docker push shaheenshoukath/shaheen-portfolio:latest
docker run -d --name portfolio-container -p 8080:80 shaheen-portfolio:latest
```

Docker Hub image: [shaheenshoukath/shaheen-portfolio](https://hub.docker.com/r/shaheenshoukath/shaheen-portfolio)

![Docker Hub repository](screenshots/02-docker-hub.png)

![Portfolio running in Docker](screenshots/03-live-portfolio.png)

### Phase 3: Monitoring Server

Launched `monitoring-server` (Ubuntu, 4 GB RAM, 30 GB EBS), then installed Prometheus and Grafana and enabled both on boot.

```bash
sudo apt install prometheus -y && sudo systemctl enable --now prometheus
# after installing Grafana
sudo systemctl enable --now grafana-server
```

![Grafana service running](screenshots/04-grafana-service.png)

### Phase 4: Node Exporter and Prometheus

Installed Node Exporter on `portfolio-server`, added this job to `prometheus.yml` and restarted Prometheus.

```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['<private-ip>:9100']
```

![Prometheus targets UP](screenshots/05-prometheus-targets.png)

### Phase 5: Grafana Dashboard

Added Prometheus (`http://localhost:9090`) as a data source and imported **Node Exporter Full** (ID `1860`) to watch CPU, memory, disk and network.

![Grafana dashboard](screenshots/06-grafana-dashboard.png)

## Security Groups

| Instance | Port | Purpose | Source |
|---|---|---|---|
| portfolio-server | 22 | SSH | My IP |
| portfolio-server | 80 | Nginx (Phase 1) | Testing access |
| portfolio-server | 8080 | Docker container | Testing access |
| portfolio-server | 9100 | Node Exporter | monitoring-server security group |
| monitoring-server | 22 | SSH | My IP |
| monitoring-server | 9090 | Prometheus | My IP only |
| monitoring-server | 3000 | Grafana | My IP only |

## Author

**Shaheen Shoukath** ([GitHub](https://github.com/Shaheenshoukath))
