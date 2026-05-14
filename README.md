# Docker Monitoring Stack

Stack completo de monitoramento para Docker com metricas, logs, alertas e dashboards hierarquicos.

## Componentes

| Servico | Funcao | Porta |
|---|---|---|
| Prometheus | Banco de metricas | 9090 |
| Grafana 10.4 | Visualizacao e dashboards | 3000 |
| Loki + Promtail | Coleta e busca de logs | 3100 |
| cAdvisor | Metricas de containers | 8080 |
| Node Exporter | Metricas do host | 9100 |
| Alertmanager | Gerenciamento de alertas | 9093 |
| Pushgateway | Receber metricas push | 9091 |

## Dashboards

| Dashboard | Pasta | Descricao |
|---|---|---|
| Cluster Overview | Overview | Visao executiva: CPU, Memory, Nodes, Containers, Restarts |
| Node Monitoring | Infrastructure | CPU, Load, Memory, Disk, IO Wait, Network por node |
| Swarm Services | Applications | Servicos por stack, restarts, CPU/Memory/Network por service |
| Stack Monitoring | Applications | CPU/Memory/Storage/Network por stack com drill-down por container |
| Container Deep Dive | Troubleshooting | CPU throttling, OOM, memory working set, file descriptors, logs Loki |
| Container Logs | Troubleshooting | Logs com filtro por container e level |
| Docker Containers | Legacy | Dashboard original |
| Docker Host | Legacy | Dashboard original |
| Monitor Services | Legacy | Dashboard original |
| Nginx | Legacy | Dashboard original |

## Pre-requisitos

- Docker >= 20.x
- Docker Compose v2 (local) ou Docker Swarm + Portainer (producao)

## Variaveis de ambiente

O arquivo `.env` na raiz do projeto:

```
ADMIN_USER=admin
ADMIN_PASSWORD=admin
```

---

## Instalacao - Ambiente Local (Docker Compose)

Para desenvolvimento e testes locais. Tudo sobe automaticamente, sem acoes manuais.

### 1. Clonar o repositorio

```bash
git clone <repo-url>
cd dash-monitoramento
```

### 2. Subir o stack

```bash
docker-compose -f docker-compose.local.yml up -d
```

### 3. Acessar

| Servico | URL |
|---|---|
| **Grafana** | http://localhost:3000 (admin / admin) |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| cAdvisor | http://localhost:8080 |
| Loki | http://localhost:3100 |

### 4. Verificar

```bash
docker-compose -f docker-compose.local.yml ps
```

Todos os 8 servicos devem estar `Up`.

### Comandos uteis

```bash
# Parar
docker-compose -f docker-compose.local.yml down

# Parar e limpar volumes (reset completo)
docker-compose -f docker-compose.local.yml down -v

# Ver logs
docker-compose -f docker-compose.local.yml logs -f grafana

# Reiniciar apenas um servico
docker-compose -f docker-compose.local.yml restart grafana

# Reload do Prometheus sem restart
curl -X POST http://localhost:9090/-/reload
```

### Arquitetura local

```
docker-compose.local.yml
  |
  +-- prometheus (bind mount ./prometheus/)
  +-- grafana    (bind mount ./grafana/provisioning/)
  +-- loki       (bind mount ./loki/)
  +-- promtail   (bind mount ./promtail/)
  +-- alertmanager (bind mount ./alertmanager/)
  +-- nodeexporter
  +-- cadvisor
  +-- pushgateway
```

Todos os arquivos de configuracao e dashboards sao carregados via bind mount. Nenhuma acao manual necessaria.

---

## Instalacao - Ambiente Producao (Docker Swarm + Portainer)

Para producao com Docker Swarm, gerenciado via Portainer. Usa Docker Configs imutaveis em vez de bind mounts.

> Guia completo com screenshots e detalhes: [`.doc/guia-deploy-portainer.md`](.doc/guia-deploy-portainer.md)

### Prerequisitos

- Docker Swarm inicializado no servidor
- Portainer acessivel
- Stack `monitoring` ja existente com as configs externas (`loki_config`, `promtail_config`, `prometheus_config`, `alertmanager_config`)

### Passo 1 - Criar Docker Configs no Portainer

Acessar **Portainer > Configs** e criar **14 novas configs**, uma a uma:

Clicar em **Add config**, preencher o **Name** e colar o conteudo do arquivo correspondente em **Config data**:

#### Prometheus (2 configs)

| Name | Arquivo de origem no repo |
|---|---|
| `recording_rules_config` | `prometheus/recording_rules.yml` |
| `prometheus_config_v2` | `prometheus/prometheus.yml` |

#### Grafana - Provisioning (2 configs)

| Name | Arquivo de origem no repo |
|---|---|
| `grafana_datasources` | `grafana/provisioning/datasources/datasource.yml` |
| `grafana_dashboard_provider` | `grafana/provisioning/dashboards/dashboard.yml` |

#### Grafana - Dashboards novos (5 configs)

| Name | Arquivo de origem no repo |
|---|---|
| `grafana_dashboard_cluster_overview` | `grafana/provisioning/dashboards/overview/01-cluster-overview.json` |
| `grafana_dashboard_node_monitoring` | `grafana/provisioning/dashboards/infrastructure/02-node-monitoring.json` |
| `grafana_dashboard_swarm_services` | `grafana/provisioning/dashboards/applications/03-swarm-services.json` |
| `grafana_dashboard_stack_monitoring` | `grafana/provisioning/dashboards/applications/04-stack-monitoring.json` |
| `grafana_dashboard_container_deep_dive` | `grafana/provisioning/dashboards/troubleshooting/05-container-deep-dive.json` |

#### Grafana - Dashboards existentes (5 configs)

| Name | Arquivo de origem no repo |
|---|---|
| `grafana_dashboard_container_logs` | `grafana/provisioning/dashboards/troubleshooting/container-logs-mercadogeral.json` |
| `grafana_dashboard_docker_containers` | `grafana/provisioning/dashboards/legacy/docker_containers.json` |
| `grafana_dashboard_docker_host` | `grafana/provisioning/dashboards/legacy/docker_host.json` |
| `grafana_dashboard_monitor_services` | `grafana/provisioning/dashboards/legacy/monitor_services.json` |
| `grafana_dashboard_nginx` | `grafana/provisioning/dashboards/legacy/nginx_container.json` |

### Passo 2 - Verificar configs criadas

Em **Portainer > Configs**, confirmar que existem **17 configs** no total:

- 3 ja existentes: `alertmanager_config`, `loki_config`, `promtail_config`
- 1 a substituir: `prometheus_config` (sera trocada por `prometheus_config_v2`)
- 14 novas criadas no Passo 1

### Passo 3 - Atualizar a Stack

1. Acessar **Portainer > Stacks > monitoring**
2. Substituir o conteudo do editor pelo `docker-compose.yml` do repositorio
3. **Atencao**: na secao `configs` no final, a config do Prometheus deve apontar para a v2:

```yaml
configs:
  prometheus_config:
    external: true
    name: prometheus_config_v2       # <-- aponta para a nova versao
  recording_rules_config:
    external: true
  grafana_datasources:
    external: true
  # ... resto das configs
```

4. Clicar em **Update the stack**

### Passo 4 - Validar

Aguardar ~30 segundos e verificar:

1. **Prometheus** - Logs sem erros, recording rules ativas em Status > Rules
2. **Grafana** - Acessar via browser:
   - Data Sources: 2 datasources (Prometheus + Loki) com teste OK
   - Dashboards: 5 novas pastas (Overview, Infrastructure, Applications, Troubleshooting, Legacy)
   - Cada dashboard carrega dados

---

## Estrutura do Projeto

```
dash-monitoramento/
  docker-compose.yml              # Compose producao (Swarm + Portainer)
  docker-compose.local.yml        # Compose local (desenvolvimento)
  .env                            # Credenciais Grafana
  prometheus/
    prometheus.yml                # Config producao (Swarm DNS SD + relabel)
    prometheus.local.yml          # Config local (static_configs)
    recording_rules.yml           # Recording rules pre-calculadas
    alert.rules                   # Regras de alerta
  alertmanager/
    config.yml                    # Config do Alertmanager
  loki/
    loki-config.yml               # Config do Loki
  promtail/
    promtail-config.yml           # Config do Promtail
  grafana/
    provisioning/
      datasources/
        datasource.yml            # Prometheus + Loki
      dashboards/
        dashboard.yml             # Providers por pasta
        overview/                 # Cluster Overview
        infrastructure/           # Node Monitoring
        applications/             # Swarm Services + Stack Monitoring
        troubleshooting/          # Container Deep Dive + Logs
        legacy/                   # Dashboards originais (backup)
  .doc/
    analise-gpt.md                # Analise do estado anterior
    plano-implementacao-dashboards.md  # Plano de implementacao
    guia-deploy-portainer.md      # Guia detalhado Portainer
    guia-ambiente-local.md        # Guia detalhado ambiente local
```

## Alertas

Os alertas estao definidos em `prometheus/alert.rules`:

| Alerta | Condicao | Severidade |
|---|---|---|
| `monitor_service_down` | Target down por 30s | critical |
| `high_cpu_load` | Load avg > 1.5 por 30s | warning |
| `high_memory_load` | Memoria > 85% por 30s | warning |
| `high_storage_load` | Disco > 85% por 30s | warning |

O Alertmanager envia notificacoes para Slack (configurar webhook em `alertmanager/config.yml`).

## Documentacao adicional

- [Analise do estado anterior](.doc/analise-gpt.md)
- [Plano de implementacao](.doc/plano-implementacao-dashboards.md)
- [Guia de deploy Portainer](.doc/guia-deploy-portainer.md)
- [Guia ambiente local](.doc/guia-ambiente-local.md)

## Creditos

Fork de [stefanprodan/dockprom](https://github.com/stefanprodan/dockprom)
