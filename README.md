<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/diagnos/integration/HEAD/.github/assets/diagnos-lockup-white.svg">
    <img src="https://raw.githubusercontent.com/diagnos/integration/HEAD/.github/assets/diagnos-lockup-gradient.svg" alt="diagnos" width="220">
  </picture>
</p>

<p align="center">
  <b>The diagnos REST API lives in <a href="https://github.com/diagnos/integration/tree/HEAD/api">diagnos/integration</a>.</b><br>
  <sub>A API REST da diagnos vive em diagnos/integration.</sub>
</p>

<p align="center">
  <a href="https://github.com/diagnos/integration/tree/HEAD/api"><img alt="Abrir diagnos/integration/api" src="https://img.shields.io/badge/open-diagnos%2Fintegration%2Fapi-14b8a6?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<hr>

> [!NOTE]
> 🇺🇸 This repository is a signpost — no code lives here. The API is a self-hosted REST facade (FastAPI, **mutual TLS
> only**) over the diagnos SDK, so both live in the same repository and ship together.
> 🇧🇷 Este repositório é uma placa de sinalização — nenhum código mora aqui. A API é uma fachada REST que você hospeda
> (FastAPI, **só mTLS**) sobre o SDK da diagnos, então os dois vivem no mesmo repositório e saem juntos.

## Already know what you want? · Já sabe o que quer?

```sh
git clone https://github.com/diagnos/integration && cd integration
docker build -f api/Dockerfile -t diagnos-api .
docker run --rm -p 8443:8443 \
  -e DIAGNOS_API_TOKEN=apikey-… \
  -e DIAGNOS_API_MTLS_CA_FILE=/certs/clients-ca.pem \
  -e DIAGNOS_API_TLS_CERT_FILE=/certs/server.pem \
  -e DIAGNOS_API_TLS_KEY_FILE=/certs/server-key.pem \
  -v "$PWD/certs:/certs:ro" diagnos-api
```

```sh
curl --cert client.pem --key client-key.pem --cacert clients-ca.pem \
  https://localhost:8443/v1/patients
```

## Where to go · Para onde ir

| 🇺🇸 I want to… · 🇧🇷 Eu quero… | |
|---|---|
| See every route and error code · Ver toda rota e código de erro | [`integration/api`](https://github.com/diagnos/integration/tree/HEAD/api#readme) |
| Generate the mTLS certificates · Gerar os certificados mTLS | [`openssl` walkthrough · passo a passo](https://github.com/diagnos/integration/tree/HEAD/api#readme) |
| Deploy with Compose or Kubernetes · Subir com Compose ou Kubernetes | [`integration/api/deploy`](https://github.com/diagnos/integration/tree/HEAD/api/deploy#readme) |
| Report a bug or ask for a feature · Reportar bug ou pedir feature | [Issues](https://github.com/diagnos/integration/issues) |
| Report a vulnerability · Reportar vulnerabilidade | [Security advisories](https://github.com/diagnos/integration/security/advisories/new) |
| Use it from Python instead · Usar direto pelo Python | [`integration/sdk`](https://github.com/diagnos/integration/tree/HEAD/sdk#readme) |

<br>

<p align="center">
  <sub><a href="https://github.com/diagnos/integration/releases">Releases</a> · <a href="https://diagnos.health">diagnos.health</a></sub>
</p>
