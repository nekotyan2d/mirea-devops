# Стек мониторинга (`monitoring/`)

Конфигурация мониторинга сервера `devops-vm` и Docker-контейнеров на базе Prometheus, Grafana, Node Exporter и cAdvisor (Практическая работа № 14).

## Состав файлов

- `compose.yml` — описание сервисов (`prometheus`, `grafana`, `node-exporter`, `cadvisor`, `demo`) и именованных томов (`prometheus-data`, `grafana-data`).
- `prometheus.yml` — интервалы опроса (`15s`), параметры TSDB (`7d` / `1GB`) и `scrape_configs` для `prometheus`, `node`, `cadvisor`.
- `datasources.yml` — provisioning источника данных Prometheus (`uid: prometheus-lab`) для Grafana.
- `dashboard.json` — экспортированный дашборд Grafana `DevOps VM — Рычажков` (5 панелей: `VM CPU`, `VM RAM`, `Container CPU`, `Container RAM`, `Targets`).

## Запуск и доступ

1. Проверка конфигурации и запуск на VM:

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

2. Все службы слушают только `127.0.0.1` (`3000`, `9090`, `9100`, `18080`). Доступ с управляющего узла осуществляется через SSH-туннель:

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 -p 2222 devops@192.168.73.128
```

3. Остановка без удаления именованных томов:

```bash
sudo docker compose down
```
