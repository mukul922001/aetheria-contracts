# aetheria-contracts

The **single source of truth** for the shapes of messages Aetheria services exchange. Contract-first
(ADR-0003): the specs here are authoritative; services generate their DTOs/clients from them.

> Part of the Aetheria polyrepo (ADR-0001). Services never import each other's code — they agree
> here instead.

## Layout
```
openapi/   REST API specs (OpenAPI 3.1), one folder per service + version
  auth/v1/auth.openapi.yaml
proto/     gRPC service/message schemas (Protobuf)      — added when needed
avro/      Kafka event schemas (Avro)                    — added when needed
```

## Versioning (semver)
Each spec has a `info.version` (`MAJOR.MINOR.PATCH`) AND a path/URL version (`/api/v1`, `.../v1/...`).
- **PATCH** — docs/typo, no shape change.
- **MINOR** — backward-compatible additions (new optional field, new endpoint).
- **MAJOR** — breaking change → new path version (`v2`), consumers regenerate.

See [CHANGELOG.md](CHANGELOG.md).

## Validate a spec
```bash
npx --yes @redocly/cli@latest lint openapi/auth/v1/auth.openapi.yaml
```

## Generate a typed client (example: TypeScript for the web app)
```bash
npx --yes @openapitools/openapi-generator-cli generate \
  -i openapi/auth/v1/auth.openapi.yaml \
  -g typescript-fetch \
  -o ../aetheria-web/src/generated/auth
```

## Current specs
| Service | Spec | Version |
|---------|------|---------|
| auth | [openapi/auth/v1/auth.openapi.yaml](openapi/auth/v1/auth.openapi.yaml) | 1.0.0 |
