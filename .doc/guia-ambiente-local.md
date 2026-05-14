# Guia - Ambiente Local de Desenvolvimento

> Subir o stack completo de monitoramento localmente com um unico comando.
> Sem Swarm, sem Portainer, sem acoes manuais.

---

## Requisitos

- Docker Desktop (ou Docker Engine + Docker Compose v2)
- WSL2, Linux ou macOS (no Windows usar Docker Desktop com WSL2 backend)

---

## Estrutura de arquivos necessaria

Todos os arquivos ja estao no repositorio. Verifique se tem a seguinte estrutura:

```
dash-monitoramento/
  docker-compose.local.yml          <- compose para local
  .env                              <- credenciais do Grafana
  prometheus/
    prometheus.local.yml            <- config do Prometheus (sem Swarm DNS)
    recording_rules.yml             <- recording rules
    alert.rules                     <- regras de alerta
  alertmanager/
    config.yml                      <- config do Alertmanager
  loki/
    loki-config.yml                 <- config do Loki
  promtail/
    promtail-config.yml             <- config do Promtail
  grafana/
    provisioning/
      datasources/
        datasource.yml              <- datasources (Prometheus + Loki)
      dashboards/
        dashboard.yml               <- providers por pasta
        overview/
          01-cluster-overview.json
        infrastructure/
          02-node-monitoring.json
        applications/
          03-swarm-services.json
          04-stack-monitoring.json
        troubleshooting/
          05-container-deep-dive.json
          container-logs-mercadogeral.json
        legacy/
          docker_containers.json
          docker_host.json
          monitor_services.json
          nginx_container.json
```

---

## Como subir

### Comando unico

```bash
docker-compose -f docker-compose.local.yml up -d
```

### Verificar se tudo subiu

```bash
docker-compose -f docker-compose.local.yml ps
```

Todos os 8 servicos devem estar `Up`:

```
NAME                    STATUS
cadvisor                Up
grafana                 Up
loki                    Up
nodeexporter            Up
prometheus              Up
promtail                Up
alertmanager            Up
pushgateway             Up
```

### Acessar

| Servico | URL | Credenciais |
|---|---|---|
| **Grafana** | http://localhost:3000 | admin / admin (do .env) |
| Prometheus | http://localhost:9090 | - |
| Alertmanager | http://localhost:9093 | - |
| cAdvisor | http://localhost:8080 | - |
| Loki | http://localhost:3100 | - |
| Pushgateway | http://localhost:9091 | - |

---

## Dashboards disponiveis

Ao abrir Grafana (http://localhost:3000), ir em **Dashboards**:

| Pasta | Dashboard | Descricao |
|---|---|---|
| **Overview** | Cluster Overview | Visao executiva: CPU, Memory, Nodes, Containers, Restarts |
| **Infrastructure** | Node Monitoring | CPU, Load, Memory, Disk, IO Wait, Network por node |
| **Applications** | Swarm Services | Servicos por stack, restarts, CPU/Memory/Network por service |
| **Applications** | Stack Monitoring | CPU/Memory/Storage/Network por stack com drill-down |
| **Troubleshooting** | Container Deep Dive | CPU throttling, OOM, memory working set, logs Loki |
| **Troubleshooting** | Container Logs | Logs com filtro por container e level |
| **Legacy** | Docker Containers | Dashboard original (backup) |
| **Legacy** | Docker Host | Dashboard original (backup) |
| **Legacy** | Monitor Services | Dashboard original (backup) |
| **Legacy** | Nginx | Dashboard original (backup) |

---

## Diferencas do ambiente de producao (Swarm)

| Aspecto | Local (dev) | Producao (Swarm) |
|---|---|---|
| Compose | `docker-compose.local.yml` | `docker-compose.yml` |
| Service discovery | `static_configs` (nomes de service) | `dns_sd_configs` (`tasks.*`) |
| Prometheus config | `prometheus.local.yml` | `prometheus.yml` (com relabel) |
| Grafana provisioning | bind mount `./grafana/provisioning` | Docker configs |
| Loki/Promtail configs | bind mount `./loki/` `./promtail/` | Docker configs externas |
| Node Exporter / cAdvisor | 1 instancia | modo global (1 por node) |
| Traefik | nao exposto | HTTPS via Traefik |
| Label `swarm_node` | nao disponivel | disponivel via relabel |

---

## Comandos uteis

### Parar tudo

```bash
docker-compose -f docker-compose.local.yml down
```

### Parar e limpar volumes (reset completo)

```bash
docker-compose -f docker-compose.local.yml down -v
```

### Ver logs

```bash
docker-compose -f docker-compose.local.yml logs -f grafana
docker-compose -f docker-compose.local.yml logs -f prometheus
```

### Reiniciar apenas um service

```bash
docker-compose -f docker-compose.local.yml restart grafana
```

### Reload do Prometheus sem restart

O Prometheus tem `--web.enable-lifecycle` habilitado:

```bash
curl -X POST http://localhost:9090/-/reload
```

---

## Troubleshooting

### Grafana sem dashboards

Verificar se o bind mount esta correto:

```bash
docker-compose -f docker-compose.local.yml exec grafana ls -la /etc/grafana/provisioning/dashboards/
```

Deve mostrar: `dashboard.yml`, `overview/`, `infrastructure/`, `applications/`, `troubleshooting/`, `legacy/`

### Prometheus sem metricas

Verificar targets:

```bash
curl -s http://localhost:9090/api/v1/targets | python -m json.tool
```

Se os targets estiverem `down`, verificar se os servicos estao na mesma rede:

```bash
docker network inspect monitor-net
```

### Recording rules nao aparecem

```bash
curl -s http://localhost:9090/api/v1/rules | python -m json.tool
```

Deve mostrar 3 grupos: `cluster_rules`, `node_rules`, `stack_rules`.

### Loki nao recebe logs

Verificar logs do Promtail:

```bash
docker-compose -f docker-compose.local.yml logs promtail
```

Erro comum no Windows: o path `/var/lib/docker/containers` nao existe no host. Promtail precisa de acesso aos logs do Docker. No Docker Desktop com WSL2, montar o path do WSL.

### No Windows sem WSL2

O `nodeexporter` e `cadvisor` nao funcionam corretamente no Windows nativo (precisam de /proc, /sys). Use Docker Desktop com WSL2 backend ou comente esses servicos no compose.

---

## Fluxo de desenvolvimento

```
1. Editar dashboard JSON em grafana/provisioning/dashboards/...
2. Restart Grafana: docker-compose -f docker-compose.local.yml restart grafana
3. Verificar resultado em http://localhost:3000
4. Repetir
```

Para edicao rapida de dashboards:

1. Editar via UI do Grafana
2. Exportar o JSON (Dashboard settings > JSON Model)
3. Salvar no arquivo correspondente no repo
4. Commit
