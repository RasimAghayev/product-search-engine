# Product Search Engine Template

A production-ready product search engine template for rapid project initialization. This template provides a solid foundation for building scalable, high-performance search services with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Search Engines**: Elasticsearch, OpenSearch, MeiliSearch, Typesense, Algolia
- **Features**: Full-text search, faceted search, autocomplete, typo tolerance, synonyms, personalization
- **Indexing**: Real-time, batch, incremental, CDC-based indexing
- **Ranking**: BM25, vector similarity, learning-to-rank, business rules
- **Analytics**: Search analytics, click tracking, conversion tracking, A/B testing
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, query performance
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-search` - Go with Elasticsearch client, Bleve
   - `java-search` - Java 21 with Spring Boot 3, Elasticsearch client
   - `python-search` - Python 3.11 with FastAPI, elasticsearch-py
   - `node-search` - Node.js 20 with Fastify, @elastic/elasticsearch
   - `rust-search` - Rust with Axum, elasticsearch-rs
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/product-search-engine.git my-search-engine
cd my-search-engine

# Choose your stack (example: Go)
cp -r templates/go-search/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
product-search-engine/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-search/          # Go template
│   ├── java-search/        # Java/Spring Boot template
│   ├── python-search/      # Python/FastAPI template
│   ├── node-search/        # Node.js/Fastify template
│   └── rust-search/        # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Search Engine | Features | Status |
|-------|----------|-----------|---------------|----------|--------|
| Go | Go 1.22+ | Chi | Elasticsearch, MeiliSearch | Vector, Facets, Autocomplete | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | Elasticsearch, OpenSearch | Vector, LTR, Personalization | ✅ Stable |
| Python | Python 3.11+ | FastAPI | Elasticsearch, Typesense | Vector, Facets, Analytics | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | Elasticsearch, Algolia | Vector, Autocomplete, A/B | ✅ Stable |
| Rust | Rust 1.75+ | Axum | Elasticsearch, MeiliSearch | Vector, Facets, Real-time | 🚧 Beta |

Each stack includes:
- Full-text search with BM25
- Vector/semantic search (dense/sparse embeddings)
- Faceted navigation and filtering
- Autocomplete and suggestions
- Typo tolerance and fuzzy matching
- Synonym management
- Personalization and ranking rules
- Real-time indexing with CDC
- Batch and incremental indexing
- Search analytics and click tracking
- A/B testing framework
- Multi-tenancy support
- Rate limiting and quotas
- Comprehensive audit logging
- OpenAPI/Swagger documentation
- Complete test suite

## Search Features

### Query Types
- **Full-text**: Match, multi-match, query string, simple query string
- **Vector**: kNN, hybrid (BM25 + vector), sparse vectors
- **Structured**: Term, terms, range, exists, prefix, wildcard
- **Compound**: Bool, boosting, constant_score, dis_max
- **Geo**: Geo-distance, geo-bounding-box, geo-polygon

### Facets & Aggregations
- Terms, histogram, date_histogram, range
- Significant terms, top_hits, stats
- Nested and reverse_nested aggregations
- Pipeline aggregations (derivative, moving_avg)

### Relevance & Ranking
- **BM25**: Configurable k1, b parameters
- **Vector Similarity**: Cosine, dot product, L2
- **Learning to Rank**: XGBoost, LightGBM, LambdaMART
- **Business Rules**: Pinning, boosting, burying, slotting
- **Personalization**: User signals, collaborative filtering

### Autocomplete & Suggestions
- Completion suggester (prefix)
- Phrase suggester (did-you-mean)
- Term suggester (typo correction)
- Context-aware suggestions

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- Search engine (Elasticsearch, OpenSearch, MeiliSearch)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, contract, relevance tests
3. **Build** - Multi-arch Docker images with SBOM
4. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

```bash
# Application
SERVICE_NAME=product-search
ENVIRONMENT=development
LOG_LEVEL=debug

# Database (for metadata, analytics)
DATABASE_URL=postgresql://user:pass@localhost:5432/search_db
DATABASE_POOL_SIZE=20

# Redis (cache, rate limiting, sessions)
REDIS_URL=redis://localhost:6379/0

# Search Engine (Elasticsearch)
ELASTICSEARCH_URLS=http://localhost:9200
ELASTICSEARCH_USERNAME=elastic
ELASTICSEARCH_PASSWORD=xxx
ELASTICSEARCH_CA_CERT=xxx

# Alternative: MeiliSearch
MEILISEARCH_URL=http://localhost:7700
MEILISEARCH_API_KEY=xxx

# Alternative: Typesense
TYPESENSE_URL=http://localhost:8108
TYPESENSE_API_KEY=xxx

# Vector Search (for embeddings)
VECTOR_DIMENSIONS=768
EMBEDDING_MODEL=sentence-transformers/all-mpnet-base-v2
EMBEDDING_API_URL=http://embedding-service:8000

# Analytics
CLICKHOUSE_URL=http://localhost:8123
CLICKHOUSE_DATABASE=search_analytics

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Features
ENABLE_VECTOR_SEARCH=true
ENABLE_FACETS=true
ENABLE_AUTOCOMPLETE=true
ENABLE_PERSONALIZATION=true
ENABLE_ANALYTICS=true
ENABLE_AB_TESTING=true
```

## Deployment

### Docker Compose (Local)

```bash
docker-compose up -d
docker-compose logs -f search-engine
docker-compose down
```

### Kubernetes

```bash
kubectl apply -k kubernetes/overlays/dev
kubectl apply -k kubernetes/overlays/prod
kubectl get pods -n search
```

### Helm

```bash
helm install product-search ./kubernetes/helm/product-search \
  --namespace search --create-namespace \
  --values ./kubernetes/helm/product-search/values-dev.yaml
```

## Observability

### Metrics
- Query throughput (QPS)
- Latency percentiles (p50, p95, p99)
- Index size and document count
- Cache hit rates
- Error rates by type
- Relevance metrics (CTR, conversion)

### Logging
- Structured JSON logging
- Correlation IDs for request tracing
- Slow query logging
- Audit logging for index mutations

### Tracing
- OpenTelemetry instrumentation
- Distributed tracing across services
- Custom spans for search operations

### Health Checks
- Liveness/Readiness/Startup probes
- Dependency health (DB, Redis, Elasticsearch)
- Index health (green/yellow/red status)

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning
- SBOM generation
- Secret detection
- TLS for search engine connections
- API key authentication
- Rate limiting and abuse prevention

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Search Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/search` | Search products |
| POST | `/api/v1/search` | Advanced search |
| GET | `/api/v1/search/suggest` | Autocomplete |
| GET | `/api/v1/search/facets` | Get facets |

### Index Management
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/index` | Create index |
| PUT | `/api/v1/index/{name}` | Update index settings |
| POST | `/api/v1/index/{name}/documents` | Bulk index documents |
| DELETE | `/api/v1/index/{name}/documents/{id}` | Delete document |

### Analytics
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/analytics/queries` | Query analytics |
| GET | `/api/v1/analytics/clicks` | Click tracking |
| GET | `/api/v1/analytics/conversions` | Conversion tracking |

## Testing

```bash
make test-unit
make test-integration
make test-relevance
make test-load
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.