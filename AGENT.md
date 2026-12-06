# Agent Guide

## Scope
- This is a Java 17 Spring/MQTT proxy artifact used by Home Stack services; `rest-proxy` and other consumers depend on its published API and behavior.
- MQTT TLS and certificate setup are described in `README.md`.

## Development
- Build with `./mvnw clean package`; run focused tests with `./mvnw test` (check the POM's test-skip setting).
- Preserve MQTT connection, TLS, and message contracts; coordinate changes with `rest-proxy` and service consumers.
- Never generate or commit private keys, passwords, broker credentials, or real certificates as part of routine development. Do not publish artifacts or push images unless explicitly asked.