# Guia de Deploy via Portainer

> Guia para implantar o stack de monitoramento **do zero** em um ambiente Docker Swarm gerenciado via Portainer.
> Datasources e dashboards sao configurados manualmente via interface do Grafana.
> Nenhum acesso ao terminal e necessario.

***

## Visao geral

| O que                  | Como                                                         |
| ---------------------- | ------------------------------------------------------------ |
| Prometheus config      | Docker Config `prometheus_config`                            |
| Recording rules        | Docker Config `recording_rules_config`                       |
| Loki config            | Docker Config `loki_config`                                  |
| Promtail config        | Docker Config `promtail_config`                              |
| Alertmanager config    | Docker Config `alertmanager_config`                          |
| Grafana datasources    | Criados manualmente na UI do Grafana                         |
| Grafana dashboards     | Importados manualmente via JSON na UI do Grafana             |
| Grafana docker-compose | Sem configs - usa apenas o volume `grafana_data` persistente |

**Vantagem**: menos configs no Portainer (5 vs 14 do guia automatizado), Grafana fica independente do provisioning, dashboards podem ser ajustados via UI sem redeploy.

**Desvantagem**: configuracao manual do Grafana apos o deploy (2 datasources + 6 dashboards).

***

## Volumes e Retencao

Cada servico que precisa persistir dados usa um **named volume** do Docker. Esses volumes sobrevivem a redeploys da stack - os dados NAO sao perdidos quando o container e recriado.

### Resumo dos volumes

| Volume              | Servico      | Path no container  | O que armazena                                  | Retencao                                                 | Perigo                                      |
| ------------------- | ------------ | ------------------ | ----------------------------------------------- | -------------------------------------------------------- | ------------------------------------------- |
| `prometheus_data`   | Prometheus   | `/prometheus`      | Metricas TSDB (time-series database)            | 200h (8.3 dias) via `--storage.tsdb.retention.time=200h` | **Perde metricas historicas apos 8.3 dias** |
| `grafana_data`      | Grafana      | `/var/lib/grafana` | Dashboards, datasources, usuarios, preferencias | Sem limite (cresce com uso)                              | **Perde toda config manual se apagado**     |
| `loki_data`         | Loki         | `/tmp/loki`        | Logs indexados e chunks                         | Sem limite (cresce indefinidamente)                      | **Logs acumulam sem cleanup**               |
| `alertmanager_data` | Alertmanager | `/alertmanager`    | Estado de notificacoes e silencios              | Efemero                                                  | Baixo impacto (estado temporario)           |

### Alertas importantes

> **PROMETHEUS**: A retencao e de apenas 200h (\~8.3 dias). Metricas mais antigas sao descartadas automaticamente. Para historico maior, alterar `--storage.tsdb.retention.time` (ex: `720h` = 30 dias) - isso aumenta o uso de disco proporcionalmente.

> **LOKI**: Nao ha retention automatica configurada (`retention_deletes_enabled: false`). Os logs acumulam indefinidamente no volume. Monitorar o uso de disco e, se necessario, ativar retention editando a `loki_config`.

> **BACKUP**: Os volumes nao tem backup automatico. Se o node do Swarm for perdido, os dados dos volumes nesse node sao perdidos. Considere agendar backups do `grafana_data` e `prometheus_data` se os dados forem criticos.

### O que acontece em cada cenario

| Cenario                                   | Impacto nos dados                                   |
| ----------------------------------------- | --------------------------------------------------- |
| `docker service update` (redeploy)        | Nenhum - volumes persistem                          |
| `docker stack rm` + `docker stack deploy` | Nenhum - volumes persistem                          |
| `docker volume rm`                        | **Perda total** dos dados daquele volume            |
| Node do Swarm falha                       | **Perda dos volumes** daquele node (sem replicacao) |
| Limpeza com `docker system prune`         | Nao afeta named volumes (somente anonymous volumes) |

***

## Resumo das Docker Configs

Serao criadas **5 Docker Configs** no Portainer. Cada uma contem o conteudo de um arquivo de configuracao do repositorio:

| Nome da Config           | Arquivo de origem no repo        |
| ------------------------ | -------------------------------- |
| `prometheus_config`      | `prometheus/prometheus.yml`      |
| `recording_rules_config` | `prometheus/recording_rules.yml` |
| `loki_config`            | `loki/loki-config.yml`           |
| `promtail_config`        | `promtail/promtail-config.yml`   |
| `alertmanager_config`    | `alertmanager/config.yml`        |

***

## PASSO A PASSO

***

### PASSO 1 - Criar as 5 Docker Configs no Portainer

Para CADA config abaixo:

1. Ir em **Configs** no menu lateral do Portainer
2. Clicar em **"Add config"**
3. Preencher **Name** e **Config data** (colar o conteudo do arquivo)
4. Clicar em **"Create the config"**

***

#### 1.1 - `prometheus_config`

**Name:** `prometheus_config`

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

***

#### 1.2 - `recording_rules_config`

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

***

#### 1.3 - `loki_config`

**Name:** `loki_config`

**Conteudo:** copiar o conteudo inteiro do arquivo `loki/loki-config.yml`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  path_prefix: /tmp/loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks
      rules_directory: /tmp/loki/rules
  replication_factor: 1
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /tmp/loki/boltdb-shipper-active
    cache_location: /tmp/loki/boltdb-shipper-cache
    shared_store: filesystem
  filesystem:
    directory: /tmp/loki/storage

limits_config:
  reject_old_samples: true
  reject_old_samples_max_age: 168h

chunk_store_config:
  max_look_back_period: 0s

table_manager:
  retention_deletes_enabled: false
  retention_period: 0s
```

</details>

***

#### 1.4 - `promtail_config`

**Name:** `promtail_config`

**Conteudo:** copiar o conteudo inteiro do arquivo `promtail/promtail-config.yml`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
        filters:
          - name: label
            values: ["container"]
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'container'
      - source_labels: ['__meta_docker_container_log_stream']
        target_label: 'stream'
```

</details>

***

#### 1.5 - `alertmanager_config`

**Name:** `alertmanager_config`

**Conteudo:** copiar o conteudo inteiro do arquivo `alertmanager/config.yml`

<details>
<summary>Clique para ver o conteudo</summary>

```yaml
route:
    receiver: 'slack'

receivers:
    - name: 'slack'
      slack_configs:
          - send_resolved: true
            text: "{{ .CommonAnnotations.description }}"
            username: 'Prometheus'
            channel: '#prometheus'
            api_url: 'https://hooks.slack.com/services/<webhook-id>'
```

> **IMPORTANTE**: Substituir `<webhook-id>` pelo webhook real do Slack antes de criar a config. Se nao usa Slack, pode criar com qualquer valor e ajustar depois.

</details>

***

### PASSO 1 - Checklist

Apos criar todas, ir em **Configs** no Portainer e confirmar:

```
[ ] alertmanager_config
[ ] loki_config
[ ] prometheus_config
[ ] promtail_config
[ ] recording_rules_config
```

**Total: 5 configs**

***

### PASSO 2 - Criar a Stack no Portainer

1. Ir em **Stacks** no menu lateral
2. Clicar em **"Add stack"**
3. **Name**: `monitoring`
4. **Build method**: selecionar **"Web editor"**
5. Colar o compose abaixo no editor:

```yaml
networks:
  monitor-net:
    name: monitor-net
  traefik_public:
    external: true

volumes:
  prometheus_data: {}
  grafana_data: {}
  loki_data: {}
  alertmanager_data: {}

services:
  prometheus:
    image: prom/prometheus:v2.17.1
    configs:
      - source: prometheus_config
        target: /etc/prometheus/prometheus.yml
      - source: recording_rules_config
        target: /etc/prometheus/recording_rules.yml
    volumes:
      - prometheus_data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--web.console.libraries=/etc/prometheus/console_libraries"
      - "--web.console.templates=/etc/prometheus/consoles"
      - "--storage.tsdb.retention.time=200h"
      - "--web.enable-lifecycle"
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    networks:
      - monitor-net
    labels:
      org.label-schema.group: "monitoring"

  alertmanager:
    image: prom/alertmanager:v0.20.0
    configs:
      - source: alertmanager_config
        target: /etc/alertmanager/config.yml
    volumes:
      - alertmanager_data:/alertmanager
    command:
      - "--config.file=/etc/alertmanager/config.yml"
      - "--storage.path=/alertmanager"
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    networks:
      - monitor-net
    labels:
      org.label-schema.group: "monitoring"

  nodeexporter:
    image: prom/node-exporter:v0.18.1
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - "--path.procfs=/host/proc"
      - "--path.rootfs=/rootfs"
      - "--path.sysfs=/host/sys"
      - "--collector.filesystem.ignored-mount-points=^/(sys|proc|dev|host|etc)($$|/)"
    deploy:
      mode: global
      endpoint_mode: dnsrr
      restart_policy:
        condition: on-failure
    networks:
      - monitor-net
    labels:
      org.label-schema.group: "monitoring"

  cadvisor:
    image: ghcr.io/google/cadvisor
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
      - /sys/fs/cgroup:/sys/fs/cgroup:ro
    privileged: true
    devices:
      - /dev/kmsg
    deploy:
      mode: global
      endpoint_mode: dnsrr
      restart_policy:
        condition: on-failure
    networks:
      - monitor-net
    labels:
      org.label-schema.group: "monitoring"

  grafana:
    image: grafana/grafana:10.4.2
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - 3000:3000
    environment:
      - GF_SECURITY_ADMIN_USER=${ADMIN_USER}
      - GF_SECURITY_ADMIN_PASSWORD=${ADMIN_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
      labels:
        - traefik.enable=true
        - traefik.http.routers.monitoring.rule=Host(`monitoring-hml.teamsix.tech`)
        - traefik.http.routers.monitoring.service=monitoring
        - traefik.http.routers.monitoring.entrypoints=websecure
        - traefik.http.routers.monitoring.tls.certresolver=le
        - traefik.http.routers.monitoring.tls=true
        - traefik.http.services.monitoring.loadbalancer.server.port=3000
    labels:
      - org.label-schema.group="monitoring"
    networks:
      - traefik_public
      - monitor-net

  pushgateway:
    image: prom/pushgateway:v1.2.0
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    networks:
      - monitor-net
    labels:
      org.label-schema.group: "monitoring"

  loki:
    image: grafana/loki:2.9.2
    command: -config.file=/etc/loki/loki-config.yml
    configs:
      - source: loki_config
        target: /etc/loki/loki-config.yml
    volumes:
      - loki_data:/tmp/loki
    networks:
      - monitor-net
    deploy:
      replicas: 1
      mode: replicated

  promtail:
    image: grafana/promtail:2.9.2
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock
    command: -config.file=/etc/promtail/promtail-config.yml
    configs:
      - source: promtail_config
        target: /etc/promtail/promtail-config.yml
    networks:
      - monitor-net
    deploy:
      mode: global

configs:
  loki_config:
    external: true
  promtail_config:
    external: true
  prometheus_config:
    external: true
  recording_rules_config:
    external: true
  alertmanager_config:
    external: true
```

1. Na aba **"Environment variables"**, adicionar:

| Variavel         | Valor                                              |
| ---------------- | -------------------------------------------------- |
| `ADMIN_USER`     | `admin`                                            |
| `ADMIN_PASSWORD` | `admin` (**alterar para senha forte em producao**) |

1. Clicar em **"Deploy the stack"**
2. Aguardar a mensagem "Stack successfully deployed"

***

### PASSO 3 - Verificar os servicos

Aguardar \~30 segundos apos o deploy. Ir em **Containers** no Portainer e confirmar:

| Servico                  | Quantidade esperada | Status  |
| ------------------------ | ------------------- | ------- |
| monitoring\_prometheus   | 1                   | Running |
| monitoring\_grafana      | 1                   | Running |
| monitoring\_loki         | 1                   | Running |
| monitoring\_alertmanager | 1                   | Running |
| monitoring\_pushgateway  | 1                   | Running |
| monitoring\_nodeexporter | 1 por node          | Running |
| monitoring\_cadvisor     | 1 por node          | Running |
| monitoring\_promtail     | 1 por node          | Running |

#### Verificar Prometheus especificamente

1. Clicar em `monitoring_prometheus.XXX` > **Logs**
2. Verificar se nao ha erros como "cannot load config"
3. Opcional: clicar em **Exec** e rodar:
   ```
   wget -qO- localhost:9090/api/v1/rules
   ```
   Deve mostrar os 3 grupos de recording rules (`cluster_rules`, `node_rules`, `stack_rules`)

***

### PASSO 4 - Criar Datasources no Grafana (manual)

Acessar o Grafana via browser: `https://monitoring-hml.teamsix.tech` (ou `http://<ip>:3000`)

Login com usuario e senha definidos nas variaveis de ambiente (default: `admin` / `admin`).

> **IMPORTANTE**: os UIDs dos datasources devem ser EXATAMENTE os abaixo. Os dashboards usam esses UIDs fixos. Se forem diferentes, os dashboards nao vao carregar dados.

#### 4.1 - Prometheus

1. Ir em **Configuration** (engrenagem) > **Data Sources**
2. Clicar em **"Add data source"**
3. Selecionar **Prometheus**
4. Preencher:
   - **Name:** `Prometheus`
   - **URL:** `http://prometheus:9090`
   - **Access:** Server (default)
5. Clicar no nome do datasource no topo da pagina - alterar o campo **UID** para: `dfftz32as737ke`
6. Clicar em **"Save & test"**
7. Deve mostrar "Successfully queried the Prometheus API."

> **Dica**: No Grafana 10.4, o campo UID fica visivel ao clicar no nome do datasource no topo da pagina de edicao.

#### 4.2 - Loki

1. Ir em **Configuration** > **Data Sources**
2. Clicar em **"Add data source"**
3. Selecionar **Loki**
4. Preencher:
   - **Name:** `Loki`
   - **URL:** `http://loki:3100`
   - **Access:** Server (default)
5. Clicar no nome do datasource no topo da pagina - alterar o campo **UID** para: `efftz097f4utce`
6. Clicar em **"Save & test"**
7. Deve mostrar "Data source connected and ready."

***

### PASSO 5 - Criar Pastas no Grafana

Antes de importar os dashboards, criar as pastas organizacionais:

1. Ir em **Dashboards** (menu lateral)
2. Clicar em **"New"** > **"New folder"**
3. Criar as pastas na seguinte ordem:

| Nome da pasta     | Objetivo                      |
| ----------------- | ----------------------------- |
| `Overview`        | Visao executiva do cluster    |
| `Infrastructure`  | Metricas por node             |
| `Applications`    | Metricas por stack e service  |
| `Troubleshooting` | Detalhes por container e logs |

***

### PASSO 6 - Importar Dashboards (manual via JSON)

Para CADA dashboard abaixo, repetir este procedimento:

1. Ir em **Dashboards** > **"New"** > **"Import"**
2. Clicar em **"Upload JSON file"**
3. Selecionar o arquivo JSON correspondente do repositorio
4. Na tela de opcoes:
   - **Name**: manter o nome que vier do JSON
   - **Folder**: selecionar a pasta correta (da tabela abaixo)
   - **UID**: manter o que vier do JSON (nao alterar)
   - **Prometheus**: selecionar o datasource Prometheus criado no Passo 4.1
   - **Loki**: selecionar o datasource Loki criado no Passo 4.2 (quando solicitado)
5. Clicar em **"Import"**

***

#### 6.1 - Cluster Overview

| Campo            | Valor                                                               |
| ---------------- | ------------------------------------------------------------------- |
| Arquivo          | `grafana/provisioning/dashboards/overview/01-cluster-overview.json` |
| Pasta            | `Overview`                                                          |
| UID do dashboard | `cluster-overview`                                                  |

Contem: CPU/Memory gauges, Nodes Up, Containers Running, Network, Restart Rate, drill-down para outros dashboards.

***

#### 6.2 - Node Monitoring

| Campo            | Valor                                                                    |
| ---------------- | ------------------------------------------------------------------------ |
| Arquivo          | `grafana/provisioning/dashboards/infrastructure/02-node-monitoring.json` |
| Pasta            | `Infrastructure`                                                         |
| UID do dashboard | `node-monitoring`                                                        |

Contem: seletor de node ($node), CPU by mode, Load avg, Memory breakdown, Disk usage, IO Wait, Network. Link de drill-down para Stack Monitoring.

***

#### 6.3 - Swarm Services

| Campo            | Valor                                                                 |
| ---------------- | --------------------------------------------------------------------- |
| Arquivo          | `grafana/provisioning/dashboards/applications/03-swarm-services.json` |
| Pasta            | `Applications`                                                        |
| UID do dashboard | `swarm-services`                                                      |

Contem: seletor de stack ($stack), services por stack, CPU/Memory/Network por service, Restart count, link de drill-down para Container Deep Dive.

***

#### 6.4 - Stack Monitoring

| Campo            | Valor                                                                   |
| ---------------- | ----------------------------------------------------------------------- |
| Arquivo          | `grafana/provisioning/dashboards/applications/04-stack-monitoring.json` |
| Pasta            | `Applications`                                                          |
| UID do dashboard | `stack-monitoring`                                                      |

Contem: seletor de stack e service, CPU/Memory/Storage/Network por stack com drill-down por container, top containers, rede por service.

***

#### 6.5 - Container Deep Dive

| Campo            | Valor                                                                         |
| ---------------- | ----------------------------------------------------------------------------- |
| Arquivo          | `grafana/provisioning/dashboards/troubleshooting/05-container-deep-dive.json` |
| Pasta            | `Troubleshooting`                                                             |
| UID do dashboard | `container-deep-dive`                                                         |

Contem: seletores $stack > $service > $container, CPU throttling, OOM kills, memory working set, file descriptors, logs Loki inline. **Usa Loki como segundo datasource.**

***

#### 6.6 - Container Logs

| Campo            | Valor                                                                              |
| ---------------- | ---------------------------------------------------------------------------------- |
| Arquivo          | `grafana/provisioning/dashboards/troubleshooting/container-logs-mercadogeral.json` |
| Pasta            | `Troubleshooting`                                                                  |
| UID do dashboard | `container-logs-mercadogeral`                                                      |

Contem: filtro por container e level, logs do Loki. **Usa apenas Loki como datasource.**

***

### PASSO 7 - Validar

#### 7.1 Verificar Prometheus

1. No Portainer, ir em **Containers** > `monitoring_prometheus.XXX` > **Logs**
2. Sem erros de "cannot load config" ou "unknown field"
3. Opcional: acessar `http://<ip>:9090/targets` (via port-forward ou rede interna) e confirmar targets UP

#### 7.2 Verificar Grafana

1. Acessar Grafana via browser
2. **Data Sources**: 2 datasources com teste OK
   - Prometheus (UID: `dfftz32as737ke`)
   - Loki (UID: `efftz097f4utce`)
3. **Dashboards**: verificar cada dashboard novo:

| Dashboard           | Pasta           | O que verificar                                            |
| ------------------- | --------------- | ---------------------------------------------------------- |
| Cluster Overview    | Overview        | Gauges CPU/Memory com valores; Nodes Up > 0                |
| Node Monitoring     | Infrastructure  | Selecionar node em $node; graficos carregam                |
| Swarm Services      | Applications    | Selecionar stack; CPU/Memory por service aparecem          |
| Stack Monitoring    | Applications    | Variaveis $stack/$service carregam dados                   |
| Container Deep Dive | Troubleshooting | Selecionar stack > service > container; logs Loki aparecem |
| Container Logs      | Troubleshooting | Selecionar container; logs do Loki carregam                |

**Se mostrar "No data":**

- As recording rules levam \~1 minuto apos o deploy para gerar dados
- Verificar se o datasource UID esta correto
- Verificar se os targets do Prometheus estao UP

#### 7.3 Verificar drill-down entre dashboards

1. Abrir **Cluster Overview**
2. Clicar em um link de drill-down (ex: "Node Monitoring")
3. Confirmar que abre o dashboard correto com os filtros aplicados

Os links de drill-down usam os UIDs dos dashboards:

- `cluster-overview` -> `node-monitoring` -> `stack-monitoring`
- `cluster-overview` -> `swarm-services` -> `container-deep-dive`

***

## ROLLBACK (se algo der errado)

### Stack nao sobe

1. Ir em **Stacks > monitoring**
2. Verificar logs de cada container com erro
3. Problemas comuns:
   - Configs com nome errado: ir em **Configs** e verificar que os nomes correspondem exatamente
   - Network `traefik_public` nao existe: criar a network antes de deployar
   - Volume ja existe de outra stack: remover o volume conflitante ou renomear

### Prometheus nao carrega config

1. Ir em **Containers** > `monitoring_prometheus.XXX` > **Logs**
2. Se mostrar "cannot load config", a Docker Config esta com conteudo invalido
3. Deletar a config `prometheus_config` no Portainer e recriar com o conteudo correto
4. O container precisa ser recriado: ir em **Stacks > monitoring** e clicar **"Update"**

### Grafana nao acessivel

1. Verificar se o container esta rodando: **Containers** > `monitoring_grafana.XXX`
2. Verificar se Traefik esta rodando e a network `traefik_public` esta acessivel
3. Acesso direto (sem Traefik): `http://<ip-do-node>:3000`

### Remover tudo e comecar de novo

1. Ir em **Stacks > monitoring > Remove stack** (marcar "Remove volumes" se quiser reset completo)
2. Ir em **Configs** e deletar as 5 configs criadas
3. Recomecar do PASSO 1

***

## CHECKLIST FINAL

```
PRE-REQUISITOS:
  [ ] Docker Swarm ativo
  [ ] Portainer acessivel
  [ ] Network traefik_public existe
  [ ] Traefik com cert resolver le configurado

CRIAR CONFIGS (PASSO 1):
  [ ] prometheus_config criada
  [ ] recording_rules_config criada
  [ ] loki_config criada
  [ ] promtail_config criada
  [ ] alertmanager_config criada

CRIAR STACK (PASSO 2):
  [ ] Stack "monitoring" criada no Portainer
  [ ] Variaveis ADMIN_USER / ADMIN_PASSWORD configuradas
  [ ] Stack deployada com sucesso

VERIFICAR SERVICOS (PASSO 3):
  [ ] 8 servicos rodando (total: 1+1+1+1+1 + N nodes * 3)
  [ ] Prometheus sem erros nos logs
  [ ] Recording rules ativas (3 grupos)

CRIAR DATASOURCES (PASSO 4):
  [ ] Prometheus datasource criado (UID: dfftz32as737ke)
  [ ] Loki datasource criado (UID: efftz097f4utce)
  [ ] Ambos com teste OK

CRIAR PASTAS (PASSO 5):
  [ ] Overview
  [ ] Infrastructure
  [ ] Applications
  [ ] Troubleshooting

IMPORTAR DASHBOARDS (PASSO 6):
  [ ] Cluster Overview -> Overview
  [ ] Node Monitoring -> Infrastructure
  [ ] Swarm Services -> Applications
  [ ] Stack Monitoring -> Applications
  [ ] Container Deep Dive -> Troubleshooting
  [ ] Container Logs -> Troubleshooting

VALIDACAO (PASSO 7):
  [ ] Cada dashboard carrega dados
  [ ] Drill-down entre dashboards funciona
  [ ] Logs do Loki aparecem no Container Deep Dive

POS-DEPLOY:
  [ ] Monitorar uso de disco dos volumes (prometheus_data, loki_data)
  [ ] Considerar ajustar retencao do Prometheus (default: 200h)
  [ ] Considerar ativar retention do Loki (default: sem limite)
  [ ] Alterar senha padrao do Grafana
  [ ] Configurar webhook real do Slack no alertmanager_config
```

***

## Comparacao com o guia de deploy via configs

| Aspecto                  | Guia via configs (`guia-deploy-portainer.md`) | Este guia (manual)                            |
| ------------------------ | --------------------------------------------- | --------------------------------------------- |
| Docker Configs           | 14 configs                                    | 5 configs                                     |
| Esforco no Portainer     | Medio (criar 14 configs)                      | Baixo (criar 5 configs)                       |
| Esforco no Grafana       | Zero (auto-provisionado)                      | Medio (2 datasources + 6 dashboards)          |
| Reprodutibilidade        | Alta (tudo no compose)                        | Media (depende de acao manual)                |
| Rollback                 | Reverter compose                              | Reverter compose + dashboards ficam no volume |
| Atualizacao de dashboard | Trocar config + redeploy                      | Importar novo JSON no Grafana                 |
| Quando usar              | Deploy automatizado, equipe grande            | Deploy rapido, testes, equipe pequena         |

