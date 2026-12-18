---
hide:
  - toc
---

# Tank API reference

Everything the Tank web interface does goes through an HTTP API on the board, and
you can call the same API from your own scripts. This page is generated from Tank's
[OpenAPI description](openapi.yaml), which is maintained alongside the firmware in the
[Tank repository](https://github.com/OpenJBOD/tank/blob/main/openapi.yaml).

## Basics

Base URL
:   The board itself: `http://<address>/` or `https://<address>/`. Every route is
    available on both, when both are enabled.

Authentication
:   Every `/api/*` route except login and logout needs credentials. For scripts,
    create an [API token](../user-guide/tank/users-and-tokens.md#api-tokens) and send
    it as a bearer token. Browsers use a session cookie from `/api/login` instead.
    HTTP Basic authentication is not supported.

```bash
curl -H "Authorization: Bearer <token>" http://<address>/api/status
```

Request bodies
:   Most routes take JSON. A few take form-encoded or raw binary bodies, so check the
    request body type shown for each route.

The reference tracks the `main` branch of Tank, so it can describe routes that are
newer than the firmware on your board. Your board's version is shown on the
**Firmware** page.

## Endpoints

<swagger-ui src="openapi.yaml"/>
