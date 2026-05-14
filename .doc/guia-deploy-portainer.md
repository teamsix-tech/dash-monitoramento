# Guia de Deploy 100% via Portainer (sem acesso ao terminal)

> Toda a implementacao e feita pela interface web do Portainer.
> Nenhum comando docker e necessario no terminal.

---

## Como funciona

Tudo vira **Docker Configs** (arquivos imutaveis gerenciados pelo Swarm). Cada arquivo de configuracao vira uma config separada, que o Portainer monta dentro do container no path correto.

```
ANTES (bind mount, precisa SSH):    DEPOIS (configs, via Portainer UI):
./grafana/provisioning/...          docker config create grafana_datasources
./prometheus/prometheus.yml         docker config create prometheus_config
```

---

## Resumo das 17 Docker Configs necessarias

### Prometheus (2 configs)

| Nome da Config | Arquivo de origem |
|---|---|
| `prometheus_config` | `prometheus/prometheus.yml` (versao atualizada) |
| `recording_rules_config` | `prometheus/recording_rules.yml` (novo) |

### Grafana - Datasources (1 config)

| Nome da Config | Arquivo de origem |
|---|---|
| `grafana_datasources` | `grafana/provisioning/datasources/datasource.yml` |

### Grafana - Dashboard provider (1 config)

| Nome da Config | Arquivo de origem |
|---|---|
| `grafana_dashboard_provider` | `grafana/provisioning/dashboards/dashboard.yml` |

### Grafana - Dashboards novos (5 configs)

| Nome da Config | Arquivo de origem |
|---|---|
| `grafana_dashboard_cluster_overview` | `grafana/provisioning/dashboards/overview/01-cluster-overview.json` |
| `grafana_dashboard_node_monitoring` | `grafana/provisioning/dashboards/infrastructure/02-node-monitoring.json` |
| `grafana_dashboard_swarm_services` | `grafana/provisioning/dashboards/applications/03-swarm-services.json` |
| `grafana_dashboard_stack_monitoring` | `grafana/provisioning/dashboards/applications/04-stack-monitoring.json` |
| `grafana_dashboard_container_deep_dive` | `grafana/provisioning/dashboards/troubleshooting/05-container-deep-dive.json` |

### Grafana - Dashboards existentes migrados (5 configs)

| Nome da Config | Arquivo de origem |
|---|---|
| `grafana_dashboard_container_logs` | `grafana/provisioning/dashboards/troubleshooting/container-logs-mercadogeral.json` |
| `grafana_dashboard_docker_containers` | `grafana/provisioning/dashboards/legacy/docker_containers.json` |
| `grafana_dashboard_docker_host` | `grafana/provisioning/dashboards/legacy/docker_host.json` |
| `grafana_dashboard_monitor_services` | `grafana/provisioning/dashboards/legacy/monitor_services.json` |
| `grafana_dashboard_nginx` | `grafana/provisioning/dashboards/legacy/nginx_container.json` |

### Ja existentes (NAO criar - ja estao no Swarm)

| Nome da Config | Obs |
|---|---|
| `loki_config` | ja existe |
| `promtail_config` | ja existe |
| `alertmanager_config` | ja existe |

---

## PASSO A PASSO

---

### PASSO 1 - Backup (via Portainer)

1. Ir em **Containers**
2. Encontrar o container `monitoring_grafana.XXX`
3. Clicar no nome do container
4. Ir em **Inspect** e copiar/salvar o JSON (opcional)
5. Anotar os UIDs dos datasources:
   - Ir em **Quick Actions > Exec** (ou acessar o Grafana via browser)
   - Anotar: Prometheus UID = `dfftz32as737ke`, Loki UID = `efftz097f4utce`

---

### PASSO 2 - Criar as Docker Configs (via Portainer UI)

Para CADA config abaixo, repetir este procedimento:

1. Ir em **Configs** no menu lateral
2. Clicar em **"Add config"**
3. Preencher:
   - **Name**: o nome da config (ex: `recording_rules_config`)
   - **Config data**: colar o conteudo do arquivo correspondente
4. Clicar em **"Create the config"**

Criar nesta ordem:

---

#### 2.1 - `recording_rules_config`

**Name:** `recording_rules_config`

**Conteudo:** copiar o conteudo inteiro do arquivo `prometheus/recording_rules.yml`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
groups:
  - name: cluster_rules
    interval: 30s
    rules:
      - record: cluster:cpu_usage:percent
        expr: 100 - avg(rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100

      - record: cluster:memory_usage:percent
        expr: (1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)) * 100

      - record: cluster:containers_running:count
        expr: count(container_last_seen{name!=""})

      - record: cluster:network_throughput:bytes
        expr: sum(rate(container_network_receive_bytes_total[1m])) + sum(rate(container_network_transmit_bytes_total[1m]))

  - name: node_rules
    interval: 30s
    rules:
      - record: node:cpu_usage:percent
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100)

      - record: node:memory_usage:percent
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

      - record: node:disk_usage:percent
        expr: 100 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

  - name: stack_rules
    interval: 30s
    rules:
      - record: stack:cpu_usage:rate1m
        expr: sum by(container_label_com_docker_stack_namespace) (rate(container_cpu_usage_seconds_total{container_label_com_docker_stack_namespace!=""}[1m]))

      - record: stack:memory_usage:bytes
        expr: sum by(container_label_com_docker_stack_namespace) (container_memory_usage_bytes{container_label_com_docker_stack_namespace!=""})

      - record: stack:restarts:rate1h
        expr: sum by(container_label_com_docker_stack_namespace) (changes(container_start_time_seconds{container_label_com_docker_stack_namespace!=""}[1h]))
```

</details>

---

#### 2.2 - `prometheus_config` (ATUALIZAR - substituir a existente)

A config `prometheus_config` ja existe no Swarm. Docker configs sao imutaveis, entao precisamos criar com nome diferente.

**Name:** `prometheus_config_v2`

**Conteudo:** copiar o conteudo inteiro do arquivo `prometheus/prometheus.yml`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s

  external_labels:
      monitor: 'docker-host-alpha'

rule_files:
  - "alert.rules"
  - "recording_rules.yml"

scrape_configs:
  - job_name: 'nodeexporter'
    scrape_interval: 5s
    dns_sd_configs:
      - names:
          - 'tasks.nodeexporter'
        type: 'A'
        port: 9100
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        regex: '([^:]+):.*'
        replacement: '${1}'
      - source_labels: [__address__]
        target_label: swarm_node
        regex: '([^:]+):.*'
        replacement: '${1}'

  - job_name: 'cadvisor'
    scrape_interval: 5s
    dns_sd_configs:
      - names:
          - 'tasks.cadvisor'
        type: 'A'
        port: 8080
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        regex: '([^:]+):.*'
        replacement: '${1}'
      - source_labels: [__address__]
        target_label: swarm_node
        regex: '([^:]+):.*'
        replacement: '${1}'

  - job_name: 'prometheus'
    scrape_interval: 10s
    static_configs:
      - targets:
          - 'localhost:9090'

  - job_name: 'pushgateway'
    scrape_interval: 10s
    honor_labels: true
    static_configs:
      - targets:
          - 'pushgateway:9091'

alerting:
  alertmanagers:
  - scheme: http
    static_configs:
    - targets:
      - 'alertmanager:9093'
```

</details>

---

#### 2.3 - `grafana_datasources`

**Name:** `grafana_datasources`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
apiVersion: 1

deleteDatasources:
  - name: ''
    orgId: 0

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    orgId: 1
    url: http://prometheus:9090
    uid: dfftz32as737ke
    basicAuth: false
    isDefault: true
    editable: true

  - name: Loki
    type: loki
    access: proxy
    orgId: 1
    url: http://loki:3100
    uid: efftz097f4utce
    basicAuth: false
    isDefault: false
    editable: true
```

</details>

---

#### 2.4 - `grafana_dashboard_provider`

**Name:** `grafana_dashboard_provider`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
apiVersion: 1

providers:
  - name: 'Overview'
    orgId: 1
    folder: 'Overview'
    type: file
    disableDeletion: false
    editable: true
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards/overview
    folderUid: overview

  - name: 'Infrastructure'
    orgId: 1
    folder: 'Infrastructure'
    type: file
    disableDeletion: false
    editable: true
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards/infrastructure
    folderUid: infrastructure

  - name: 'Applications'
    orgId: 1
    folder: 'Applications'
    type: file
    disableDeletion: false
    editable: true
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards/applications
    folderUid: applications

  - name: 'Troubleshooting'
    orgId: 1
    folder: 'Troubleshooting'
    type: file
    disableDeletion: false
    editable: true
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards/troubleshooting
    folderUid: troubleshooting

  - name: 'Legacy'
    orgId: 1
    folder: 'Legacy'
    type: file
    disableDeletion: false
    editable: true
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards/legacy
    folderUid: legacy
```

</details>

---

#### 2.5 a 2.14 - Dashboards JSON (10 configs)

Para CADA dashboard abaixo, criar uma config com o nome especificado e colar o **conteudo inteiro do arquivo JSON** correspondente.

| # | Nome da Config | Arquivo de origem (path no projeto) |
|---|---|---|
| 2.5 | `grafana_dashboard_cluster_overview` | `grafana/provisioning/dashboards/overview/01-cluster-overview.json` |
| 2.6 | `grafana_dashboard_node_monitoring` | `grafana/provisioning/dashboards/infrastructure/02-node-monitoring.json` |
| 2.7 | `grafana_dashboard_swarm_services` | `grafana/provisioning/dashboards/applications/03-swarm-services.json` |
| 2.8 | `grafana_dashboard_stack_monitoring` | `grafana/provisioning/dashboards/applications/04-stack-monitoring.json` |
| 2.9 | `grafana_dashboard_container_deep_dive` | `grafana/provisioning/dashboards/troubleshooting/05-container-deep-dive.json` |
| 2.10 | `grafana_dashboard_container_logs` | `grafana/provisioning/dashboards/troubleshooting/container-logs-mercadogeral.json` |
| 2.11 | `grafana_dashboard_docker_containers` | `grafana/provisioning/dashboards/legacy/docker_containers.json` |
| 2.12 | `grafana_dashboard_docker_host` | `grafana/provisioning/dashboards/legacy/docker_host.json` |
| 2.13 | `grafana_dashboard_monitor_services` | `grafana/provisioning/dashboards/legacy/monitor_services.json` |
| 2.14 | `grafana_dashboard_nginx` | `grafana/provisioning/dashboards/legacy/nginx_container.json` |

**Procedimento para cada uma (repetir 10x):**

1. Ir em **Configs > Add config**
2. **Name**: o nome da config (ex: `grafana_dashboard_cluster_overview`)
3. **Config data**: abrir o arquivo JSON no projeto, selecionar tudo (Ctrl+A), copiar (Ctrl+C), colar (Ctrl+V)
4. Clicar em **"Create the config"**

---

### PASSO 3 - Verificar todas as configs criadas

Ir em **Configs** no Portainer e confirmar que existem **14 novas configs** (alem das 3 ja existentes):

```
Configs existentes (NAO apagar):
  [x] alertmanager_config
  [x] loki_config
  [x] prometheus_config         <- sera substituida pela v2
  [x] promtail_config

Configs novas criadas no PASSO 2:
  [x] grafana_dashboard_cluster_overview
  [x] grafana_dashboard_container_deep_dive
  [x] grafana_dashboard_container_logs
  [x] grafana_dashboard_docker_containers
  [x] grafana_dashboard_docker_host
  [x] grafana_dashboard_monitor_services
  [x] grafana_dashboard_node_monitoring
  [x] grafana_dashboard_nginx
  [x] grafana_dashboard_provider
  [x] grafana_dashboard_stack_monitoring
  [x] grafana_dashboard_swarm_services
  [x] grafana_datasources
  [x] prometheus_config_v2
  [x] recording_rules_config
```

**Total: 17 configs** (3 originais + 14 novas, sendo `prometheus_config_v2` substitui `prometheus_config`)

---

### PASSO 4 - Atualizar a Stack no Portainer

1. Ir em **Stacks** no menu lateral
2. Clicar na stack **monitoring**
3. No editor, **substituir TODO o conteudo** pelo novo `docker-compose.yml`

**IMPORTANTE:** Na secao `configs` no final do arquivo, a config do Prometheus precisa apontar para a v2:

```yaml
configs:
  # configs ja existentes (NAO ALTERAR)
  loki_config:
    external: true
  promtail_config:
    external: true
  alertmanager_config:
    external: true

  # config do prometheus - APONTAR PARA V2
  prometheus_config:
    external: true
    name: prometheus_config_v2

  # configs novas
  recording_rules_config:
    external: true
  grafana_datasources:
    external: true
  grafana_dashboard_provider:
    external: true
  grafana_dashboard_cluster_overview:
    external: true
  grafana_dashboard_node_monitoring:
    external: true
  grafana_dashboard_swarm_services:
    external: true
  grafana_dashboard_stack_monitoring:
    external: true
  grafana_dashboard_container_deep_dive:
    external: true
  grafana_dashboard_container_logs:
    external: true
  grafana_dashboard_docker_containers:
    external: true
  grafana_dashboard_docker_host:
    external: true
  grafana_dashboard_monitor_services:
    external: true
  grafana_dashboard_nginx:
    external: true
```

4. Clicar em **"Update the stack"**

---

### PASSO 5 - Aguardar e verificar

O Swarm vai recriar os containers do Prometheus e Grafana. Aguardar ~30 segundos.

#### 5.1 Verificar Prometheus

1. Ir em **Containers** no Portainer
2. Encontrar `monitoring_prometheus.XXX`
3. Clicar em **Logs** (quick action)
4. Verificar se nao ha erros como "cannot load config"
5. Se quiser verificar as rules:
   - Clicar em **Exec** no container do Prometheus
   - Rodar: `wget -qO- localhost:9090/api/v1/rules | head`
   - Deve mostrar os 3 grupos de rules

#### 5.2 Verificar Grafana

1. Acessar Grafana via browser (`https://monitoring-hml.teamsix.tech` ou `http://<ip>:3000`)
2. Ir em **Configuration > Data Sources**
   - Confirmar **2 datasources**: Prometheus + Loki
   - Clicar em cada um > **Test** > deve mostrar sucesso
3. Ir em **Dashboards**
   - Confirmar que os dashboards antigos ainda aparecem (agora na pasta **Legacy**)
   - Confirmar que as novas pastas aparecem:
     - **Overview** (1 dashboard)
     - **Infrastructure** (1 dashboard)
     - **Applications** (2 dashboards)
     - **Troubleshooting** (2 dashboards)
     - **Legacy** (4 dashboards)

---

### PASSO 6 - Validar cada dashboard novo

Abrir cada dashboard e confirmar que carrega dados:

| Dashboard | Pasta | O que verificar |
|---|---|---|
| **Cluster Overview** | Overview | Gauges CPU/Memory com valores; Nodes Up > 0 |
| **Node Monitoring** | Infrastructure | Selecionar node em $node; graficos carregam |
| **Swarm Services** | Applications | Selecionar stack; CPU/Memory por service aparecem |
| **Stack Monitoring** | Applications | Variaveis $stack/$service carregam dados |
| **Container Deep Dive** | Troubleshooting | Selecionar stack > service > container; logs Loki aparecem |
| **Container Logs** | Troubleshooting | Selecionar container; logs do Loki carregam |

**Se mostrar "No data":**
- As recording rules levam ~1 minuto apos o deploy para gerar dados
- Verificar se o datasource UID esta correto nos panels

---

### PASSO 7 - Limpeza (so apos validacao completa)

Depois de confirmar que tudo funciona:

1. Ir em **Configs** no Portainer
2. **Nao apagar** a config `prometheus_config` original (e a de seguranca para rollback)
3. Os dashboards antigos ficam na pasta **Legacy** - pode deixar ou remover via UI do Grafana

---

## ROLLBACK (se algo der errado)

### Prometheus nao sobe

1. Ir em **Stacks > monitoring > Editor**
2. Na secao `configs`, trocar:
   ```yaml
   prometheus_config:
     external: true
     name: prometheus_config_v2      # remover esta linha
   ```
   para:
   ```yaml
   prometheus_config:
     external: true                  # volta a usar a config original
   ```
3. Remover as linhas de configs novas do Grafana do docker-compose
4. Trocar o volume do Grafana de volta para bind mount:
   ```yaml
   volumes:
     - grafana_data:/var/lib/grafana
     # - ./grafana/provisioning:/etc/grafana/provisioning   # comentar de volta
   ```
5. Clicar em **"Update the stack"**

### Grafana perde dashboards

Os dashboards criados via UI e salvos no `grafana_data` volume NAO sao afetados pelo provisioning. Se perdeu algo, foi porque eram provisionados via arquivo e o Grafana resetou ao conteudo do arquivo.

### Remover configs criadas (se necessario)

1. Ir em **Configs** no Portainer
2. Clicar na config > **Remove** (so pode remover se nao estiver em uso por nenhum service)

---

## CHECKLIST FINAL

```
ANTES DE COMECAR:
  [ ] Backup do Grafana anotado (UIDs dos datasources)
  [ ] Portainer acessivel

CRIAR CONFIGS (PASSO 2):
  [ ] recording_rules_config
  [ ] prometheus_config_v2
  [ ] grafana_datasources
  [ ] grafana_dashboard_provider
  [ ] grafana_dashboard_cluster_overview
  [ ] grafana_dashboard_node_monitoring
  [ ] grafana_dashboard_swarm_services
  [ ] grafana_dashboard_stack_monitoring
  [ ] grafana_dashboard_container_deep_dive
  [ ] grafana_dashboard_container_logs
  [ ] grafana_dashboard_docker_containers
  [ ] grafana_dashboard_docker_host
  [ ] grafana_dashboard_monitor_services
  [ ] grafana_dashboard_nginx

DEPLOY (PASSO 4):
  [ ] docker-compose.yml atualizado no Portainer
  [ ] prometheus_config com name: prometheus_config_v2
  [ ] Stack atualizada com sucesso

VALIDACAO (PASSOS 5-6):
  [ ] Prometheus sem erros nos logs
  [ ] Recording rules ativas (3 grupos)
  [ ] Grafana com 2 datasources (Prometheus + Loki)
  [ ] 5 novas pastas de dashboards visiveis
  [ ] Cada dashboard novo carrega dados
```
