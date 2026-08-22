# Architecture Overview

## System Design

This document describes the architecture of the test.amberman.multiAi project.

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│              (API endpoints / Web interface)                 │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  Application Layer                           │
│     (FastAPI / Business Logic / Prompt Management)           │
├─────────────────────────────────────────────────────────────┤
│  • Prompt Service     • AI Integration    • Request Handler  │
│  • Model Validation   • Response Parsing  • Error Handling   │
└────────────┬──────────────────────────────────┬─────────────┘
             │                                  │
┌────────────▼────────────┐  ┌─────────────────▼─────────────┐
│   Database Layer        │  │   External AI Services        │
│   (SQLAlchemy ORM)      │  │   • OpenAI API                │
├────────────────────────┤  │   • Anthropic API             │
│ • Models               │  │   • Other LLM Providers       │
│ • Sessions             │  └───────────────────────────────┘
│ • Prompts              │
│ • Results/Logs         │
└────────────┬───────────┘
             │
┌────────────▼───────────────────────────────────────────────┐
│            Persistence Layer (Alembic)                      │
│              Database Migrations & Schema                   │
├───────────────────────────────────────────────────────────┤
│  PostgreSQL / SQLite (async-compatible)                    │
└───────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Application Module (`app/`)

**Purpose:** Core business logic and API handlers

**Submodules:**
- `models/` - SQLAlchemy ORM models
  - `Prompt` - AI prompt template definitions
  - `Session` - User session/conversation tracking
  - `Result` - AI response storage
  
- `database.py` - Database configuration
  - AsyncSessionLocal factory
  - Base class for all models
  - Connection pooling setup

- `services/` - Business logic (to be created)
  - `prompt_service.py` - Prompt loading and templating
  - `ai_service.py` - AI provider integrations
  - `cache_service.py` - Response caching

### 2. Migrations Module (`migrations/`)

**Purpose:** Database schema versioning and management

**Key Files:**
- `env.py` - Alembic environment configuration
- `script.py.mako` - Migration template
- `versions/` - Individual migration scripts

**Workflow:**
```
Model Changes → Auto-generate Migration → Review → Apply
                (alembic revision --autogenerate)
```

### 3. Prompts Module (`prompts/`)

**Purpose:** AI prompt template library

**Structure:**
```
prompts/
├── business-ideas.md       - Business generation
├── coding-helper.md        - Code assistance
└── example-productivity.md - Task planning
```

**Format:** Markdown with:
- Role definition
- Task specification
- Placeholder variables `[VARIABLE_NAME]`
- Output format expectations

### 4. Tests Module (`tests/`)

**Purpose:** Unit and integration tests

**Structure:**
```
tests/
├── conftest.py             - Pytest configuration & fixtures
├── test_models.py          - ORM model tests
├── test_services.py        - Business logic tests
└── test_api.py             - Endpoint tests
```

## Data Flow

### Prompt Generation Flow

```
1. User Request
   ↓
2. Load Prompt Template (from prompts/)
   ↓
3. Fill Variables & Validate Input
   ↓
4. Store Session (Database)
   ↓
5. Send to AI Service (OpenAI/Anthropic/etc)
   ↓
6. Parse Response
   ↓
7. Store Result (Database)
   ↓
8. Return to Client
```

### Database Interaction Pattern

```
User Request
   ↓
async with AsyncSessionLocal() as session:
   ├─ Query existing data (ORM)
   ├─ Create new records
   ├─ Update/Delete as needed
   └─ Auto-commit on context exit
   ↓
Response to Client
```

## Async Architecture

**Why Async?**
- Handle multiple AI API requests concurrently
- Better resource utilization
- Improved response times under load
- Native async/await syntax in Python 3.8+

**Key Libraries:**
- `SQLAlchemy[asyncio]` - Async ORM operations
- `asyncpg` - PostgreSQL async driver
- `aiosqlite` - SQLite async driver
- `FastAPI` - Async web framework (to be integrated)

## Error Handling Strategy

```
Validation Layer
   ├─ Input validation (pydantic models)
   └─ Schema validation (SQLAlchemy)
            ↓
Business Logic Layer
   ├─ API call failures → Retry with backoff
   ├─ Parsing errors → Log & fallback
   └─ Database errors → Transaction rollback
            ↓
API Response Layer
   ├─ Success: 200 + data
   ├─ Client error: 400 + message
   ├─ Server error: 500 + error_id
   └─ Retry-after headers (for rate limits)
```

## Security Considerations

### Authentication & Authorization
- API key validation (future)
- JWT tokens for sessions (future)
- Rate limiting per user/IP

### Data Protection
- Sensitive credentials in environment variables (.env)
- Database connection encryption (postgres)
- Input sanitization for SQL injection prevention
- Prompt injection prevention (template validation)

### Audit & Logging
- Session tracking for all AI requests
- Response storage for auditability
- Error logging with correlation IDs

## Scalability Patterns

### Horizontal Scaling
1. **Stateless API Layer** - Can run multiple instances
2. **Shared Database** - PostgreSQL with connection pooling
3. **Cache Layer** (Future) - Redis for prompt caching
4. **Queue System** (Future) - Celery for async tasks

### Vertical Optimization
- Connection pooling (SQLAlchemy)
- Query optimization (indexes on frequently accessed columns)
- Batch operations for bulk inserts

## Extension Points

### Adding New Prompts
1. Create markdown file in `prompts/`
2. Follow existing template format
3. Register in prompt registry

### Adding New AI Providers
1. Create service class in `app/services/ai_service.py`
2. Implement provider interface
3. Add configuration in `.env`
4. Update model to track provider

### Adding New Migrations
1. Modify SQLAlchemy models
2. Run: `alembic revision --autogenerate -m "description"`
3. Review generated migration
4. Test up/down migrations
5. Commit to repository

## Testing Strategy

### Unit Tests
- Test individual functions in isolation
- Mock external dependencies (AI APIs)
- Use pytest fixtures for setup/teardown

### Integration Tests
- Test complete workflows (database + API)
- Use test database (SQLite in-memory)
- Run migrations in test setup

### Test Coverage
- Target: >80% for critical paths
- Run: `pytest --cov=app --cov-report=html`

## Deployment Considerations

### Local Development
- SQLite database (no setup required)
- Environment variables from `.env`
- Hot reload with uvicorn

### Production
- PostgreSQL database (scalable)
- Environment variables from secrets manager
- Container-based (Docker)
- Reverse proxy (nginx)
- Load balancer for multiple instances

### Environment Parity
- Same code across all environments
- Environment-specific configuration only
- Migrations run automatically on deployment

## Performance Metrics

### Key Metrics to Track
- API response time (p50, p95, p99)
- Database query time
- AI API latency
- Error rates by provider
- Cache hit rate (future)

### Monitoring (Future)
- Prometheus metrics export
- Grafana dashboards
- Alerting on thresholds
