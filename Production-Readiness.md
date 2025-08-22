# Production Readiness

The **server is production-capable**. Add your **real tools** and the usual production hardening:

## Security
- **Authentication**: API keys (per-tenant), JWT, or mTLS. Validate on each call.
- **Authorization**: Per-tool and per-tenant allow lists.
- **CORS**: Restrict origins for any HTTP surfaces you expose.
- **Secrets**: Store in Azure Key Vault / environment variables.

## Traffic Control
- **Rate limiting**: Per API key or tenant (e.g., .NET `System.Threading.RateLimiting`).
- **Request size/timeouts**: Reject overly large payloads and enforce timeouts.

## Observability
- **Structured logging**: Correlation IDs per tool call.
- **Metrics**: QPS, latency, success/error rates by tool.
- **Tracing**: OpenTelemetry exporters.

## Reliability
- **Health endpoints** and readiness checks.
- **Retry policies** (idempotent tools only).
- **Circuit breakers** for flaky upstreams.
- **CDN/Edge** protection if exposing public endpoints.

## Deployment
- **Containers**: Multi-arch images, non-root user, minimal base image.
- **Cloud**: Azure App Service / Container Apps / AKS behind WAF (e.g., Cloudflare).
- **Private networking** where possible.

## Data
- Keep tools **stateless**; use durable stores (Redis, SQL, Blob) for state.
- Sanitize and validate all inputs/outputs.

> The included basic tools remain **educational**. Production tools should wrap **your** APIs & data systems with proper contracts and tests.
