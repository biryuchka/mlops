# ДЗ-2: HTTP и gRPC из одного образа

Все команды из `homework/02-model-service/starter/`.

## Запуск

```bash
bash run_tools.sh python download_model.py
bash run_tools.sh python -m grpc_tools.protoc -Iproto --python_out=. --grpc_python_out=. proto/predict.proto
bash run_tools.sh pytest -q

docker build -t hw2:model .
docker volume create hw2-logs

docker run -d --name hw2-http --network hw2-network -p 127.0.0.1:8000:8000 \
  --mount type=bind,source="$PWD/../assets",target=/models,readonly \
  --mount type=volume,source=hw2-logs,target=/logs \
  hw2:model http
docker run -d --name hw2-grpc --network hw2-network -p 127.0.0.1:50051:50051 \
  --mount type=bind,source="$PWD/../assets",target=/models,readonly \
  --mount type=volume,source=hw2-logs,target=/logs \
  hw2:model grpc

curl http://127.0.0.1:8000/health
docker logs hw2-grpc
```

```
{"ready":true,"model_version":"smolvlm-256m-7e3e67edbbed-caption-v1"}
gRPC ready model_version=smolvlm-256m-7e3e67edbbed-caption-v1
```

## Тесты

```
$ bash run_tools.sh pytest -q
28 passed, 1 warning in 11.32s
```

Линтер:

```
$ uvx ruff check .
All checks passed!
```

Мои тесты в `tests/test_own.py`:

- `test_image_with_max_pixels_is_accepted` — картинка 1024×1024 (ровно 1 048 576 пикселей) проходит, 1024×1025 нет. Ловит ошибку на границе, например `>=` вместо `>`.
- `test_http_base64_with_bad_padding` — строка `"abc"` в HTTP даёт 422. Ловит случай, когда битый base64 роняет обработчик и сервер отвечает 500.

## Проверка

```
$ bash run_tools.sh python check.py --http http://hw2-http:8000 --grpc hw2-grpc:50051 --report state/responses.json
...
OK: 4 captions × Python/HTTP/gRPC; 6 shared invalid inputs + invalid HTTP base64
```

Запись в каталог модели:

```
$ docker exec hw2-http python -c 'from pathlib import Path; Path("/models/write-probe").write_text("x")'
OSError: [Errno 30] Read-only file system: '/models/write-probe'
```

Журнал с gRPC `request_id` из `state/responses.json`, до замены контейнеров:

```
$ docker exec hw2-http cat /logs/requests.jsonl | grep b88b61c265254a41964f21294a02aed5
{"time": 1796166013.9422562, "protocol": "grpc", "max_new_tokens": 24, "caption": "In this image we can see two cats on the couch.", "model_version": "smolvlm-256m-7e3e67edbbed-caption-v1", "request_id": "b88b61c265254a41964f21294a02aed5", "image_sha256": "03e3947df1ec190bbcc1f3cf47e56a5b60f9415be1ba072d1837d49380538b5c"}
```

После `docker rm -f hw2-http hw2-grpc` и нового запуска HTTP с тем же томом:

```
$ docker exec hw2-http cat /logs/requests.jsonl | grep b88b61c265254a41964f21294a02aed5
{"time": 1796166013.9422562, "protocol": "grpc", "max_new_tokens": 24, "caption": "In this image we can see two cats on the couch.", "model_version": "smolvlm-256m-7e3e67edbbed-caption-v1", "request_id": "b88b61c265254a41964f21294a02aed5", "image_sha256": "03e3947df1ec190bbcc1f3cf47e56a5b60f9415be1ba072d1837d49380538b5c"}
```

Запуск без весов:

```
$ empty_dir=$(mktemp -d)
$ docker run --rm --mount type=bind,source="$empty_dir",target=/models,readonly hw2:model http
FileNotFoundError: Model files missing in /models
```

## Коротко

- По HTTP картинка идёт строкой base64 в JSON, сервис её декодирует. По gRPC идут сырые байты в поле `bytes`. Дальше в обоих случаях одни и те же байты попадают в `CaptionInput`.
- `max_new_tokens` объявлен как `optional`, поэтому через `HasField` видно, передали поле или нет. Не передали — в модель идёт `None` и она берёт 24. Явный 0 — ошибка `INVALID_ARGUMENT`.
- Веса подключены bind mount только на чтение: они уже лежат на хосте, их нельзя менять, и они не раздувают образ. Журнал лежит в Docker-томе: оба контейнера пишут в него, и он живёт отдельно от контейнеров.

## ИИ

Код сгенерировала с помощью ИИ, дальше проверяла сама. Сервисы на FastAPI и распределённые микросервисы с Kafka уже писала, с gRPC знакома по распределённым системам на Go, Docker знаю давно. Поэтому новым тут было в основном то, как gRPC устроен в питоне:

- библиотека `grpcio`: классы генерируются из `.proto` командой `python -m grpc_tools.protoc -Iproto --python_out=. --grpc_python_out=. proto/predict.proto`, в `predict_pb2.py` сообщения, в `predict_pb2_grpc.py` `PredictorStub` для клиента и `PredictorServicer` для сервера, сервер собирается через `grpc.server` с пулом потоков, ошибки отдаются через `context.abort`;
- разобрала фикс в `/predict`: без `validate=True` и обработки `binascii.Error` битый base64 (например `"abc"`) давал 500 вместо 422, это ловит `test_http_base64_with_bad_padding`;
- настроила ruff (`[tool.ruff]` в `pyproject.toml`), прогнала `ruff check`, поправила `raise ... from error` в `/predict` и порядок импортов в тестах;
- запустила pytest, все тесты проходят;
- перепроверила, что образ собирается, оба контейнера запускаются, и повторила проверки из шага 3.
