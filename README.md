## Воркшоп «Локальный LLM-стек: GPUStack, LiteLLM и Open WebUI» (рабочее название)

### Описание

Этот воркшоп посвящён сборке учебной локальной инфраструктуры для работы с языковыми моделями: от запуска модели и выдачи API до проксирования, управления ключами, guardrails и пользовательского веб-интерфейса.

В рамках воркшопа вы последовательно развернёте:

- **GPUStack в режиме Master-Worker с llama.cpp** — слой инференса. GPUStack управляет кластером и воркерами, а llama.cpp отвечает за запуск моделей.
- **LiteLLM Proxy** — слой управления доступом. Он обеспечивает OpenAI-совместимый API, виртуальные ключи, guardrails, логирование и маршрутизацию запросов.
- **Open WebUI и вспомогательные сервисы** — пользовательский слой. В него входят S3-совместимое хранилище Silo, векторная БД Milvus, Open Terminal, PostgreSQL, Redis и сам Open WebUI.

### Предварительная подготовка

0. Создайте сеть Docker командой 

```
docker network create llm-infra-workshop
```

1. Необходимо предварительно загрузить следующие образы:

```
ghcr.io/berriai/litellm:1.110.0-dev.2
postgres:16
redis:alpine
docker.io/pgsty/silo:RELEASE.2026-10-26T00-00-00Z
ghcr.io/ggml-org/llama.cpp:server
gpustack/gpustack:v2.3.0
pustack/runtime:pause
milvusdb/milvus:v3.0.3
quay.io/coreos/etcd:v3.5.18
zilliz/attu:v3.0.2
ghcr.io/open-webui/open-webui:main
ghcr.io/open-webui/open-terminal:main
```

2. Скачать модели по [ссылке](https://drive.google.com/file/d/15BTsaF6DgdZsem46MPmzCb6VkhxRR9Zt/view?usp=sharing) и распаковать архив в папку `gpustack`. Внутри каталога `models` находится подкаталог `gpustack` — путь к нему нужно указать в файлах `docker-compose.yml` для сервера и воркера вместо текущего `YOUR_MODELS_PATH`.

3. Настоятельно рекомендуется заранее подготовить API-ключ от какой-нибудь внешней LLM. Бесплатный ключ можно получить в [Z.ai](https://z.ai/manage-apikey/apikey-list). По [URL](https://api.z.ai/api/paas/v4) доступны модели `glm-4.5-flash` и `glm-4.7-flash`.

### Этапы

1. [Развёртывание GPUStack Master & Worker, а также моделей LLM и эмбеддингов](./gpustack/server/README.md)
2. [Развёртывание LiteLLM, настройка guardrails](./litellm/README.md)
3. [Настройка Open WebUI и его окружения. Использование Open WebUI](./owui/README.md)
