# System Architecture

## Table of Contents

1. [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Frontend Architecture](#frontend-architecture)
4. [Backend Architecture](#backend-architecture)
5. [Database Design](#database-design)
6. [Infrastructure](#infrastructure)
7. [Security Architecture](#security-architecture)
8. [Scalability](#scalability)

## Overview

This platform follows a modern **three-tier architecture** with clear separation of concerns:

- **Presentation Layer**: React-based frontend
- **Application Layer**: Node.js backend with business logic
- **Data Layer**: PostgreSQL database with Redis caching

### Design Principles

- **Separation of Concerns**: Clear boundaries between layers
- **Single Responsibility**: Each module has one well-defined purpose
- **DRY (Don't Repeat Yourself)**: Reusable components and services
- **SOLID Principles**: Object-oriented design best practices
- **Microservices-Ready**: Modular structure allows easy service extraction

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         USERS                                │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    Load Balancer (AWS ALB)                   │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        ▼                               ▼
┌──────────────────┐          ┌──────────────────┐
│  Frontend (CDN)  │          │  Backend (ECS)   │
│  - React/Next.js │          │  - Node.js       │
│  - TypeScript    │◄────────►│  - Express       │
│  - Static Assets │          │  - REST API      │
└──────────────────┘          └────────┬─────────┘
                                       │
                        ┌──────────────┼──────────────┐
                        ▼              ▼              ▼
                ┌─────────────┐ ┌──────────┐ ┌──────────┐
                │ PostgreSQL  │ │  Redis   │ │   S3     │
                │   (RDS)     │ │ (Cache)  │ │ (Files)  │
                └─────────────┘ └──────────┘ └──────────┘
```

---

## Frontend Architecture

### Component Structure

```
frontend/src/
├── components/
│   ├── common/           # Reusable UI components
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Modal/
│   │   └── Table/
│   ├── layout/           # Layout components
│   │   ├── Header/
│   │   ├── Footer/
│   │   └── Sidebar/
│   └── features/         # Feature-specific components
│       ├── auth/
│       ├── dashboard/
│       └── users/
├── pages/                # Next.js pages (routing)
├── hooks/                # Custom React hooks
├── services/             # API service layer
├── utils/                # Helper functions
├── types/                # TypeScript type definitions
└── styles/               # Global styles and themes
```

### State Management

**Strategy**: React Query + Context API

- **React Query**: Server state management (API data, caching)
- **Context API**: Client state (theme, user preferences)
- **Local State**: Component-specific state with useState/useReducer

### Key Design Patterns

1. **Container/Presenter Pattern**

   - Smart components (containers): Handle logic and state
   - Dumb components (presenters): Pure UI rendering

2. **Custom Hooks**

   - `useAuth()`: Authentication state and methods
   - `useApi()`: Generic API calls with error handling
   - `useForm()`: Form validation and submission

3. **Error Boundaries**
   - Graceful error handling at component tree level
   - User-friendly error messages

---

## Backend Architecture

### Layered Architecture

```
backend/src/
├── controllers/          # HTTP request handlers
│   ├── auth.controller.ts
│   ├── user.controller.ts
│   └── product.controller.ts
├── services/             # Business logic layer
│   ├── auth.service.ts
│   ├── user.service.ts
│   └── email.service.ts
├── repository/           # Data access layer
│   ├── user.repository.ts
│   └── product.repository.ts
├── middleware/           # Express middleware
│   ├── auth.middleware.ts
│   ├── errorHandler.ts
│   └── validation.ts
├── models/               # Database models/schemas
├── utils/                # Helper functions
├── config/               # Configuration files
└── index.ts              # Application entry point
```

### Request Flow

```
HTTP Request
    ↓
Middleware (auth, validation)
    ↓
Controller (request handling)
    ↓
Service (business logic)
    ↓
Repository (database access)
    ↓
Database
    ↓
Response (JSON)
```

### Design Patterns

1. **Repository Pattern**

   - Abstracts database access
   - Makes testing easier with mock repositories
   - Allows database switching without changing business logic

2. **Service Layer**

   - Contains business logic
   - Reusable across different controllers
   - Independent of HTTP layer

3. **Dependency Injection**

   - Services receive dependencies through constructor
   - Improves testability and modularity

4. **Error Handling**
   - Custom error classes for different error types
   - Centralized error handler middleware
   - Consistent error response format

---

## Database Design

### PostgreSQL Schema

**Key Tables:**

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Sessions table
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    token VARCHAR(500) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Audit logs
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    resource VARCHAR(100) NOT NULL,
    details JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Indexing Strategy

- Primary keys: Clustered index on `id`
- Foreign keys: Index for join performance
- Search fields: Index on frequently queried columns (email, username)
- Composite indexes for multi-column queries

### Redis Caching Strategy

**Cache Keys Structure:**

```
user:{userId}              # User profile data
session:{sessionId}        # Session data
product:list:page:{n}      # Paginated product lists
stats:daily:{date}         # Daily statistics
```

**TTL (Time To Live):**

- User sessions: 24 hours
- Product lists: 5 minutes
- User profiles: 1 hour
- Statistics: 15 minutes

---

## Infrastructure

### Containerization (Docker)

**Backend Dockerfile:**

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 5000
CMD ["node", "dist/index.js"]
```

### Kubernetes Deployment

**Key Resources:**

- **Deployments**: Application pods with auto-scaling
- **Services**: Load balancing and service discovery
- **ConfigMaps**: Environment configuration
- **Secrets**: Sensitive data (DB credentials, API keys)
- **Ingress**: External access routing

**High Availability:**

- Minimum 3 replicas for production
- Pod anti-affinity rules (spread across nodes)
- Health checks (liveness and readiness probes)
- Graceful shutdown handling

### CI/CD Pipeline (GitHub Actions)

```yaml
# Simplified workflow
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    - Lint code
    - Run unit tests
    - Run integration tests
    - Generate coverage report

  build:
    - Build Docker images
    - Push to container registry

  deploy:
    - Deploy to Kubernetes cluster
    - Run smoke tests
    - Monitor deployment health
```

---

## Security Architecture

### Authentication Flow

```
1. User submits credentials
   ↓
2. Backend validates credentials
   ↓
3. Generate JWT token
   ↓
4. Store session in Redis
   ↓
5. Return token to client
   ↓
6. Client stores token (httpOnly cookie)
   ↓
7. Include token in subsequent requests
   ↓
8. Backend validates token on each request
```

### Security Measures

1. **Password Security**

   - bcrypt hashing (10 rounds)
   - Password strength validation
   - Account lockout after failed attempts

2. **Token Security**

   - Short-lived JWT tokens (15 minutes)
   - Refresh tokens (7 days)
   - Token rotation on refresh

3. **API Security**

   - Rate limiting (100 requests/minute per IP)
   - CORS configuration
   - Helmet.js security headers
   - Input validation and sanitization

4. **Database Security**

   - Parameterized queries (prevent SQL injection)
   - Least privilege principle for DB users
   - Encrypted connections (SSL/TLS)
   - Regular automated backups

5. **Infrastructure Security**
   - VPC with private subnets
   - Security groups (firewall rules)
   - SSL/TLS certificates
   - Secrets management (AWS Secrets Manager)

---

## Scalability

### Horizontal Scaling

**Frontend:**

- Static assets served via CDN
- Multiple edge locations globally
- Cache-Control headers for optimization

**Backend:**

- Stateless design (session in Redis)
- Auto-scaling based on CPU/memory
- Kubernetes HPA (Horizontal Pod Autoscaler)

**Database:**

- Read replicas for read-heavy operations
- Connection pooling
- Query optimization with indexes

### Caching Strategy

**Levels:**

1. **Browser Cache**: Static assets
2. **CDN Cache**: Images, CSS, JS
3. **Application Cache**: Redis for API responses
4. **Database Cache**: Query result cache

### Performance Optimization

1. **Database**

   - Connection pooling (max 20 connections)
   - Query optimization with EXPLAIN ANALYZE
   - Materialized views for complex queries
   - Batch operations for bulk inserts

2. **API**

   - Response compression (gzip)
   - Pagination for large datasets
   - Field filtering (only return needed data)
   - API response caching

3. **Frontend**
   - Code splitting (lazy loading)
   - Tree shaking (remove unused code)
   - Image optimization (WebP, lazy loading)
   - React.memo for component memoization

### Monitoring & Observability

**Metrics:**

- Application metrics (request rate, latency)
- Infrastructure metrics (CPU, memory, disk)
- Business metrics (user signups, transactions)

**Logging:**

- Structured logging (JSON format)
- Log levels (error, warn, info, debug)
- Centralized log aggregation
- Log retention policy (30 days)

**Tracing:**

- Distributed tracing for request flow
- Performance bottleneck identification
- Error tracking and alerting

---

## Disaster Recovery

### Backup Strategy

1. **Database Backups**

   - Automated daily backups
   - Point-in-time recovery (PITR)
   - Backup retention: 30 days
   - Regular restore testing

2. **Application State**
   - Infrastructure as Code (IaC)
   - Version-controlled configurations
   - Documented recovery procedures

### High Availability

- Multi-AZ deployment
- Automatic failover for database
- Health checks with auto-recovery
- Zero-downtime deployments (rolling updates)

---

## Future Improvements

1. **GraphQL API**: Migrate from REST to GraphQL for flexible querying
2. **Microservices**: Split monolith into domain-specific services
3. **Event-Driven Architecture**: Implement message queue (RabbitMQ/Kafka)
4. **Real-time Features**: WebSocket for live updates
5. **Machine Learning**: Add recommendation engine
6. **Mobile App**: React Native mobile client

---

**Last Updated**: December 2025  
**Maintained By**: Mark Lau
