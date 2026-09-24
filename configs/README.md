# Deployment configuration

[Docker Compose](docker-compose.yml) defines 23 services: nine default services and fourteen optional services across the `rag`, `scan` and `certbot` profiles.

| File | Purpose |
| --- | --- |
| [docker-compose.yml](docker-compose.yml) | Services, networks, mounts, images and resource limits |
| [.env.example](.env.example) | Public environment template with empty secret values |
| [nginx/default.conf](nginx/default.conf) | Ingress routes, TLS, headers and auth subrequests |
| [Authelia configuration example](authelia/configuration.yml.example) | Identity configuration starting point |
| [User database example](authelia/users_database.yml.example) | Synthetic user-record structure |

Copy examples to private local files; never commit the populated copies. Runtime certificates and identity state are also private.

Start with [Getting started](../docs/GETTING_STARTED.md), [Configuration](../docs/CONFIGURATION.md), and [known integration gaps](../docs/VERIFICATION.md). Existing source includes deployment-specific literals and legacy settings that require adaptation. Do not run the entire scan profile indiscriminately.
