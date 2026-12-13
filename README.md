# Tenant-aware semantic search in Go

Start with the request a maintainer can run:

```sh
export INFRAI_API_KEY=your-key
go run .
curl -s localhost:8080/search -H 'content-type: application/json' \
  -d '{"tenant":"acme","query":"admin lifecycle"}'
```

The service computes an embedding through Infrai's OpenAI-compatible endpoint, then sends that vector to the tenant's collection. One key covers the embedding and vector calls, so the example stays a small standard-library client.

## What the handler decides

`POST /search` accepts `tenant` and `query`. The handler embeds the query, asks for five nearest vectors, and applies `{tenant: ...}` as the metadata filter. The response keeps the tenant alongside the returned results so a caller can route the answer back to the right account.

The collection named `saas-content` is expected to contain vectors whose metadata includes `tenant`. Populate it with `InfraiClient.CreateCollection` and `Upsert` from an indexing command or a one-off maintenance program. The code shows the request envelope check before using any response data; rejected business responses are returned as errors.

## Verify the decision

Run the focused test:

```sh
go test ./...
```

`TestSearchHandlerUsesTenantFilter` uses an in-process HTTP server. It checks that the business request carries the tenant filter and `top_k: 5`, without contacting a remote service.

## Files

- `search_service.go` contains the client and `/search` executable.
- `search_service_test.go` checks the request boundary.

## Before you deploy: Tenant Semantic Search Go

That's the minimal version. Before running this for real: The details below apply to Tenant Semantic Search Go.

**Account & key**

**Tenant Semantic Search Go:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Tenant Semantic Search Go: AI calls & cost**
- **Tenant Semantic Search Go:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Tenant Semantic Search Go:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
