# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack search support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with search feature overview

### Security
- Added SECURITY.md with vulnerability reporting process

## [1.0.0] - 2024-01-15

### Added
- Go search template (Elasticsearch, MeiliSearch, Vector, Facets)
- Java search template (Spring Boot 3, Elasticsearch, OpenSearch, LTR)
- Python search template (FastAPI, Elasticsearch, Typesense, Vector)
- Node.js search template (Fastify, Elasticsearch, Algolia, A/B testing)
- Rust search template (Axum, Elasticsearch, MeiliSearch) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks
- Developer guide
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Full-text search (BM25)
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

### Security
- Non-root containers, read-only root filesystem, dropped capabilities
- Security scanning in CI
- SBOM generation
- OPA policy examples
- Secret detection
- TLS for search engine connections

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes