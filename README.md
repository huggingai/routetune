# RouteTune

[RouteTune](https://routetune.huggingai.cn/) is a self-hosted model router. Compare answers to the same request, mark which ones meet your needs, and use that feedback to choose a model for future requests.

## Run locally

From the project root, run Docker Compose with the included mock provider. The three local models work without provider keys.

```sh
docker compose up --build -d
curl http://127.0.0.1:8787/health
```

Once the health check returns `"status":"ok"`, open the [console](http://127.0.0.1:8787/admin) or try a request.

```sh
curl http://127.0.0.1:8787/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"auto","messages":[{"role":"user","content":"Summarize this order in one line."}]}'
```

A fresh installation routes to `mock-strong`. Check the reply in `choices[0].message.content` and the routing details in `routetune`. Use the [API reference](http://127.0.0.1:8787/docs) for other endpoints. Run `docker compose down` to stop both containers. Named volumes retain the database and model bundles.

## Try the feedback loop

1. Open **路由数据** in the console. Download the ten sample requests, select at least two models, import the file and run the comparison.
2. Mark each answer as pass or fail in **人工标注**. Training requires at least ten fully reviewed requests. Use the mock outputs to check the workflow. Use actual model answers to assess quality.
3. Train the router, inspect the candidate in **Router 版本**, and publish it to your local instance. Send another request and check **请求记录** for the selected model and release.

To connect a real provider, add its key to a local `.env` file using the environment variable names in [compose.yaml](compose.yaml). Run `docker compose up -d` to apply changes. Add models in **模型池**, check availability and publish a new release. Check `provider_mode` and `routing_targets` in `/health` before sending work.

The default console listens on the loopback interface without authentication. To require a bearer token on business APIs, set `ROUTETUNE_API_KEY` in `.env`, recreate the container, enter the key in **访问设置**, and add `-H "Authorization: Bearer $ROUTETUNE_API_KEY"` to requests from a shell with that variable set.

## Run from source

Use Python 3.11 or later and [uv](https://docs.astral.sh/uv/). In one terminal, run the local provider.

```sh
uv sync --locked
uv run routetune mock-litellm --host 127.0.0.1 --port 4000
```

In a second terminal at the project root, initialize the router once and start the console.

```sh
uv run routetune bootstrap-labels --output artifacts/bootstrap/label-bundle
uv run routetune serve --label-bundle artifacts/bootstrap/label-bundle --models configs/models.mock.toml
```

Run `uv run pytest` to check the installation. SQLite and published releases live in `state/`. Locally generated bundles live in `artifacts/`.

## License

[Apache License 2.0](LICENSE)
