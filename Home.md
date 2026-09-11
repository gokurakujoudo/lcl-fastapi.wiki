# lcl-fastapi

### Build your routes. Let the framework run the service.

A lightweight LCL-powered FastAPI framework for Python 3.14+, with native
Windows/Linux workers, request logging, health checks, and offline Swagger UI.

**[Read the documentation →](https://gokurakujoudo.github.io/lcl-fastapi/)**

[Source](https://github.com/gokurakujoudo/lcl-fastapi) ·
[PyPI](https://pypi.org/project/lcl-fastapi/) ·
[Releases](https://github.com/gokurakujoudo/lcl-fastapi/releases) ·
[Report an issue](https://github.com/gokurakujoudo/lcl-fastapi/issues)

---

## Start small

Follow [Build a product catalog service from scratch](https://gokurakujoudo.github.io/lcl-fastapi/build-a-service/)
for a complete walkthrough from an empty directory through configuration,
typed routes, logs, verification, graceful shutdown, and deployment preparation.

1. **Install** in a Python 3.14 virtual environment: `python -m pip install lcl-fastapi==0.1.0`.
2. **Run your first service** with the [quick start](https://github.com/gokurakujoudo/lcl-fastapi#start-a-service).
3. **Compose your application** using the [minimal](https://github.com/gokurakujoudo/lcl-fastapi/tree/main/examples/minimal) and [Router/lifespan](https://github.com/gokurakujoudo/lcl-fastapi/tree/main/examples/composed) example projects.

## Find your next step

| Build | Operate | Contribute |
| --- | --- | --- |
| [Application & lifespan](https://gokurakujoudo.github.io/lcl-fastapi/application/) | [CLI commands](https://gokurakujoudo.github.io/lcl-fastapi/cli/) | [Feature inventory](https://gokurakujoudo.github.io/lcl-fastapi/features/) |
| [Configuration](https://gokurakujoudo.github.io/lcl-fastapi/configuration/) | [Windows runtime](https://gokurakujoudo.github.io/lcl-fastapi/windows/) | [Engineering checks](https://gokurakujoudo.github.io/lcl-fastapi/engineering/) |
| [Request logging](https://gokurakujoudo.github.io/lcl-fastapi/logging/) | [Linux runtime](https://gokurakujoudo.github.io/lcl-fastapi/linux/) | [Development plan](https://gokurakujoudo.github.io/lcl-fastapi/development-plan/) |
| [Health checks](https://gokurakujoudo.github.io/lcl-fastapi/health/) | [Nginx](https://gokurakujoudo.github.io/lcl-fastapi/nginx/) · [systemd](https://gokurakujoudo.github.io/lcl-fastapi/systemd/) | [Release process](https://gokurakujoudo.github.io/lcl-fastapi/releasing/) |

## What the framework owns

- **Worker lifecycle:** Uvicorn with Winloop on Windows; Gunicorn on Linux.
- **Observability:** server-generated Snowflake request IDs, contextual worker logs, and sampled health observations.
- **Local operations:** inspect status and log paths, stop gracefully, and render deployment configuration.
- **API documentation:** bundled Swagger UI assets served by your application without a CDN.

You own business routes, trusted configuration, and application resources.
The supported deployment scope is one service per machine; authentication,
hot reload, and automatic deployment are outside the framework's scope.
Read [runtime ownership](https://gokurakujoudo.github.io/lcl-fastapi/runtime/)
before designing resource lifecycles.

---

This Wiki is a navigation hub. Public contracts and executable examples are
maintained in the repository's [`docs/`](https://github.com/gokurakujoudo/lcl-fastapi/tree/main/docs)
and published to the searchable documentation site. Propose documentation
changes there so the source, tests, and website stay aligned.
