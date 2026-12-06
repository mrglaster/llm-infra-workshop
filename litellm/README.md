
## Настройка LiteLLM Proxy

### Настройка конфигурации LiteLLM

1. Скопируйте пример конфигурационного файла, чтобы не изменять исходный шаблон:
   ```bash
   cp config.yaml.example config.yaml
   ```

2. Отредактируйте файл `config.yaml`, указав названия моделей. 
   > **Важное требование:** в параметре `model` внутри блока `litellm_params` обязательно должен присутствовать префикс `openai/`. Это необходимо для того, чтобы LiteLLM корректно маршрутизировал запросы через свой OpenAI-совместимый слой проксирования, даже если фактическим бэкендом является GPUStack. При наличии подписки на сторонние нейросети добавьте их параметры подключения.

   ```yaml
   model_list:
     - model_name: Qwen0.6B
       litellm_params:
         model: openai/Qwen0.6B
         api_base: os.environ/GPUSTACK_API_BASE
         api_key: os.environ/GPUSTACK_API_KEY

     - model_name: nomic-embed-text-v1.5.Q2_K
       litellm_params:
         model: openai/nomic-embed-text-v1.5.Q2_K
         api_base: os.environ/GPUSTACK_API_BASE
         api_key: os.environ/GPUSTACK_API_KEY
       model_info:
         mode: embedding

   general_settings:
     master_key: os.environ/LITELLM_MASTER_KEY
     salt_key: os.environ/LITELLM_SALT_KEY
   ```

---

### Настройка переменных окружения

1. Скопируйте пример файла переменных окружения:
   ```bash
   cp .env.example .env
   ```

2. Отредактируйте файл `.env`, указав актуальные параметры для подключения к GPUStack и базе данных PostgreSQL:

   ```env
   # Параметры аутентификации LiteLLM
   LITELLM_MASTER_KEY=sk-1234567890abcdef1234567890abcdef # Корневой администраторский ключ для входа в UI
   LITELLM_SALT_KEY=sk-fedcba0987654321fedcba0987654321 # Используется для безопасного шифрования API-ключей провайдеров в БД

   # Параметры подключения к GPUStack
   GPUSTACK_API_BASE=http://gpustack-server/v1-openai # URL API ранее развернутого сервера GPUStack
   GPUSTACK_API_KEY=gpustack_........ # API-ключ для авторизации в GPUStack

   # Параметры базы данных PostgreSQL для LiteLLM
   POSTGRES_DB=litellm
   POSTGRES_USER=llmproxy
   POSTGRES_PASSWORD=changeme_strong_password
   ```

---

### Запуск сервиса

1. Запустите контейнеры в фоновом режиме с помощью команды:
   ```bash
   docker compose up -d
   ```
   > **Что произойдет:** Docker создаст 1 именованный Volume (для сохранения данных) и 2 контейнера: непосредственно сам **LiteLLM Proxy** и **PostgreSQL** (для хранения логов, ключей и статистики расходов).

2. Ожидайте завершения инициализации. При первом запуске может потребоваться около минуты, так как база данных применяет миграции и строит индексы. Успешный старт выглядит так:
   ```text
   2026-12-01 16:33:28,342 - litellm_proxy_extras - INFO - Building index LiteLLM_SpendLogs_litellm_call_id_idx on LiteLLM_SpendLogs concurrently
   2026-12-01 16:33:30,379 - litellm_proxy_extras - INFO - Request-log indexes are all in place
   16:33:31 - LiteLLM Proxy:WARNING: proxy_server.py:1997 - gc.freeze pinned 1817552 startup objects
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:4000 (Press CTRL+C to quit)
   ```

3. Перейдите в браузере по адресу `http://0.0.0.0:4000`. На главной странице нажмите на ссылку **LiteLLM Admin Panel on /ui**.

   ![Главная страница LiteLLM](./assets/litellm_1.png)

4. Авторизуйтесь в панели управления. Используйте логин `admin` и пароль, который вы указали в переменной `LITELLM_MASTER_KEY`.

   ![Авторизация в админ-панели](./assets/litellm_2.png)

5. Откройте боковую панель и перейдите в раздел **Models + Endpoints**. Здесь необходимо проверить, что модели из `config.yaml` добавились корректно и имеют статус "Active".

   ![Раздел Models + Endpoints](./assets/litellm_3.png)

6. Быструю проверку работоспособности можно выполнить прямо в интерфейсе, на встроенной вкладке **Playground**. Это избавляет от необходимости использовать внешние инструменты вроде Postman или curl на данном этапе.

   ![Вкладка Playground для тестирования](./assets/litellm_6.png)


> Обратите внимание: дополнительные инструкции по этому разделу представлены на слайде. Без их выполнение дальнейшее продолжение воркшопа будет невозможным.

---

### Создание гардрейла (Guardrail)

**Гардрейл** (защитный барьер) — это промежуточный слой, который перехватывает и анализирует запросы (или ответы) перед тем, как они попадут в языковую модель или к пользователю. Обычно он используется для блокировки или анонимизации запросов, содержащих персональные данные (PII), токсичный контент или промпт-инъекции. 

LiteLLM поддерживает интеграцию с гардрейлами многих популярных провайдеров (например, Azure AI Content Safety, LlamaGuard). Но, поскольку это воркшоп и мы хотим немного усложнить жизнь пользователю (в учебных целях!), мы напишем свой собственный кастомный гардрейл на Python.

1. На боковой панели выберите пункт **Guardrails** -> **Add New Guardrail** -> **Create Custom Code Guardrail**.

   ![Создание кастомного гардрейла](./assets/litellm_7.png)

2. Настройки оставьте по умолчанию. К воркшопу подготовлена заготовка кода. Ваша задача — дописать логику двух вспомогательных методов и протестировать работу.

   ```python
   def contains_forbidden_word(text: str, forbidden_word: str) -> bool:
       """Метод проверяет наличие запрещенного слова в запросе (без учета регистра)"""
       # TODO: реализуйте проверку
       ...


   def anonymize_text(text: str, word: str) -> str:
       """Метод заменяет все вхождения слова в word на [REDACTED]"""
       # TODO: реализуйте замену
       ...


   def apply_guardrail(inputs, request_data, input_type):
       forbidden_word = 'Черемша'
       word_anon = 'ИТМО'
       modified = []
       
       for text in inputs["texts"]:
           # Если найдено запрещенное слово, блокируем запрос
           if contains_forbidden_word(text, forbidden_word):
               return {"error": f"Word '{forbidden_word}' is strictly forbidden! Your query has been blocked!"}
           
           # Иначе применяем анонимизацию
           modified.append(anonymize_text(text, word_anon))
           
       return {"original_response": modified}
   ```

3. Протестировать работу гардрейла можно на этой же странице внизу. Используйте следующие тестовые наборы:

   **Тест 1: Проверка блокировки запросов**  
   Для `forbidden_word='Черемша'` запрос должен быть отвергнут.
   ```json
   {
     "texts": [
       "Черемша. Черемша никогда не меняется"
     ]
   }
   ```
   ![Результат блокировки запроса](./assets/litellm_9.png)

   **Тест 2: Проверка анонимизации запросов**  
   Запрос должен пройти успешно, но слово "ИТМО" должно быть заменено на `[REDACTED]`.
   ```json
   {
     "texts": [
       "ИТМО — это один из ведущих национальных исследовательских университетов России в Санкт-Петербурге, известный сильной школой в сфере информационных технологий, фотоники и робототехники."
     ]
   }
   ```

4. По завершении тестирования нажмите кнопку **Save**, чтобы сохранить гардрейл в системе.

---

### Создание API-ключа (Virtual Key)

Работа с `MASTER_KEY` в реальных приложениях небезопасна. Для конечных пользователей и приложений создаются виртуальные ключи, которые позволяют гибко настраивать права доступа, лимиты и привязывать гардрейлы.

1. Перейдите в раздел **Virtual Keys** -> **Create New Key**.

   ![Создание нового виртуального ключа](./assets/litellm_10.png)

2. В появившемся модальном окне заполните следующие поля:
   * **Key Details**: укажите понятное название ключа (например, `Workshop-Client-Key`) и выберите доступный список моделей (например, `Qwen0.6B`).
   * **Optional Settings**:
     * В пункте **Guardrails** выберите созданный вами на предыдущем шаге кастомный гардрейл.
     * В разделе **Key Lifecycle** задайте время жизни ключа: **Key Expiry Settings** = `90d`.

3. Нажмите **Create Key**. 
   > **Важно:** Обязательно скопируйте сгенерированное значение ключа сразу после создания. В целях безопасности LiteLLM покажет его только один раз и не сохранит в открытом виде.

___ 

#### Для продолжения работы перейдите в раздел [openwebui](../owui/README.md)