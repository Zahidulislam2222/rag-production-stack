# Client integrations

This directory is a placeholder for shareable client configuration and future examples. No independent frontend source, SDK or API client implementation is currently tracked here.

The existing browser UI and API are supplied by the LightRAG container. See [API and client integration](../docs/API_AND_CLIENTS.md) for version-specific schema verification and browser/service authentication requirements.

## Contribution requirements

A client example should document its compatible server version, authentication method, configuration variables, timeout/retry behavior, error handling and synthetic test flow. Provider credentials must stay on the server.

Use reserved example domains and unmistakably synthetic data. Do not add customer configurations, bearer tokens, personal documents or private server addresses.

## Mount behavior

Compose uses `DEV_PATH` for several source mounts, including a LightRAG client mount. Its fallback is relative to the Compose project directory; it is not guaranteed to select this top-level folder. Set an explicit intended path and review the resolved mounts before running.

See [Configuration](../docs/CONFIGURATION.md) and [Contributing](../CONTRIBUTING.md).
