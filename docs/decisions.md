# Technical Decisions

This document records key technical decisions made during the project, along with the rationale behind each choice.

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Architecture Decisions](#architecture-decisions)
3. [Database Decisions](#database-decisions)
4. [DevOps Decisions](#devops-decisions)
5. [Security Decisions](#security-decisions)

---

## Technology Stack

### Frontend: React with TypeScript

**Decision**: Use React with TypeScript for the frontend

**Rationale**:

- **React**:
  - Large ecosystem and community support
  - Component-based architecture promotes reusability
  - Virtual DOM for efficient updates
  - Strong industry adoption and job market demand
- **TypeScript**:
  - Catches type errors at compile time
  - Better IDE support and autocomplete
  - Self-documenting code through type definitions
  - Easier refactoring and maintenance
  - Reduces production bugs significantly (based on team experience)

**Alternatives Considered**:

- Vue.js: Good but smaller ecosystem
- Angular: Too opinionated and steep learning curve
- Plain JavaScript: Lacks type safety

**Trade-offs**:

- ✅ Pro: Type safety, better tooling, reduced bugs
- ❌ Con: Slightly longer development time initially
- ❌ Con: Learning curve for team members new to TypeScript

---

### Backend: Node.js with Express

**Decision**: Use Node.js with Express framework

**Rationale**:

- **JavaScript/TypeScript** across full stack reduces context switching
- **Non-blocking I/O** suitable for I/O-heavy operations
- **Large npm ecosystem** for third-party libraries
- **Fast development** with minimal boilerplate
- **JSON-native** works well with modern APIs
- **Team expertise** - team has 3+ years experience with Node.js

**Alternatives Considered**:

- Python (Django/Flask): Different language adds complexity
- Java (Spring Boot): More verbose, longer development time
- Go: Smaller ecosystem, less familiar to team

**Trade-offs**:

- ✅ Pro: Fast development, unified language
- ✅ Pro: Excellent for microservices
- ❌ Con: Single-threaded (mitigated with clustering)
- ❌ Con: Callback hell (mitigated with async/await)

---

### Framework: Next.js

**Decision**: Use Next.js on top of React

**Rationale**:

- **Server-Side Rendering (SSR)**: Better SEO and initial load performance
- **Static Site Generation (SSG)**: Pre-render pages at build time
- **API Routes**: Built-in backend API capability
- **File-based Routing**: Intuitive and reduces boilerplate
- **Image Optimization**: Automatic image optimization
- **Zero Config**: Works out of the box with sensible defaults

**Alternatives Considered**:

- Create React App: No SSR, manual routing setup
- Gatsby: More suited for static sites
- Custom Webpack setup: Too much configuration overhead

**Trade-offs**:

- ✅ Pro: Better performance and SEO
- ✅ Pro: Developer experience improvements
- ❌ Con: Vendor lock-in to Next.js
- ❌ Con: Larger bundle size than CRA

---

## Architecture Decisions

### Decision: Three-Tier Architecture

**Rationale**:

- **Separation of Concerns**: Clear boundaries between presentation, logic, and data
- **Scalability**: Each tier can scale independently
- **Maintainability**: Easy to locate and fix issues
- **Team Collaboration**: Different teams can work on different tiers
- **Testing**: Each layer can be tested independently

**Layers**:

1. **Presentation Layer**: React frontend
2. **Application Layer**: Node.js API server
3. **Data Layer**: PostgreSQL + Redis

---

### Decision: Repository Pattern

**Decision**: Implement Repository Pattern for data access

**Rationale**:

- **Abstraction**: Business logic doesn't know about database implementation
- **Testability**: Easy to mock repositories for unit tests
- **Flexibility**: Can switch databases without changing business logic
- **Single Responsibility**: Repository handles only data access

**Example**:

```typescript
// Repository handles data access
class UserRepository {
  async findById(id: string): Promise<User> {
    return await db.query("SELECT * FROM users WHERE id = $1", [id]);
  }
}

// Service handles business logic
class UserService {
  constructor(private userRepo: UserRepository) {}

  async getUser(id: string): Promise<User> {
    const user = await this.userRepo.findById(id);
    if (!user) throw new Error("User not found");
    return user;
  }
}
```

**Trade-offs**:

- ✅ Pro: Clean separation, testable, flexible
- ❌ Con: More code/files to maintain
- ❌ Con: Slight performance overhead (negligible)

---

### Decision: Monorepo Structure

**Decision**: Keep frontend and backend in same repository

**Rationale**:

- **Easier Development**: Both apps in one place
- **Shared Types**: TypeScript types can be shared
- **Atomic Changes**: Update both frontend and backend in one commit
- **Simpler CI/CD**: Single pipeline for both apps
- **Better for Small/Medium Teams**: Reduces coordination overhead

**Alternatives Considered**:

- Separate repositories: More overhead for small team
- Microservices from start: Premature optimization

**Trade-offs**:

- ✅ Pro: Simpler development and deployment
- ✅ Pro: Shared code and types
- ❌ Con: Could be split later if needed (not a major issue)

---

## Database Decisions

### Decision: PostgreSQL as Primary Database

**Decision**: Use PostgreSQL for relational data

**Rationale**:

- **ACID Compliance**: Strong data consistency guarantees
- **Relational Model**: Our data has clear relationships (users, orders, products)
- **Rich Feature Set**: JSON support, full-text search, window functions
- **Performance**: Excellent query optimizer
- **Proven at Scale**: Used by major companies
- **Open Source**: No licensing costs

**Alternatives Considered**:

- MySQL: Less advanced features than PostgreSQL
- MongoDB: Not suitable for relational data
- Microsoft SQL Server: Licensing costs

**Trade-offs**:

- ✅ Pro: Robust, feature-rich, scalable
- ✅ Pro: Excellent community and tooling
- ❌ Con: Requires learning SQL and relational design
- ❌ Con: Vertical scaling limits (mitigated with read replicas)

---

### Decision: Redis for Caching

**Decision**: Use Redis as caching layer

**Rationale**:

- **Performance**: In-memory storage, microsecond latency
- **Session Storage**: Perfect for JWT token storage
- **Cache Invalidation**: TTL and manual invalidation support
- **Pub/Sub**: Can be used for real-time features later
- **Simple**: Easy to set up and use

**Use Cases**:

1. Session management (JWT tokens)
2. API response caching
3. Rate limiting counters
4. Temporary data storage

**Alternatives Considered**:

- Memcached: Less features than Redis
- Database-only: Too slow for high-traffic scenarios

**Trade-offs**:

- ✅ Pro: Dramatic performance improvement
- ✅ Pro: Reduces database load
- ❌ Con: Another service to maintain
- ❌ Con: Data is not persisted (acceptable for cache)

---

### Decision: UUID for Primary Keys

**Decision**: Use UUID instead of auto-increment integers

**Rationale**:

- **Security**: IDs are not sequential (can't guess other IDs)
- **Distributed Systems**: No collision risk across databases
- **Merging Data**: Easy to merge data from different sources
- **API Security**: Doesn't expose record count

**Trade-offs**:

- ✅ Pro: Better security and scalability
- ✅ Pro: Works well in distributed systems
- ❌ Con: Larger storage size (128-bit vs 64-bit)
- ❌ Con: Slightly slower joins (minimal impact with indexes)

---

## DevOps Decisions

### Decision: Docker for Containerization

**Decision**: Containerize applications with Docker

**Rationale**:

- **Consistency**: Same environment in dev, staging, and production
- **Portability**: Run anywhere Docker is supported
- **Isolation**: Dependencies don't conflict
- **Scalability**: Easy to scale with Kubernetes
- **CI/CD**: Simplified deployment pipeline

**Trade-offs**:

- ✅ Pro: Environment consistency
- ✅ Pro: Easy deployment and scaling
- ❌ Con: Learning curve for team
- ❌ Con: Slightly more complex local setup

---

### Decision: Kubernetes for Orchestration

**Decision**: Use Kubernetes for container orchestration

**Rationale**:

- **Auto-scaling**: Horizontal Pod Autoscaler based on metrics
- **Self-healing**: Automatically restart failed containers
- **Load Balancing**: Built-in service discovery and load balancing
- **Rolling Updates**: Zero-downtime deployments
- **Industry Standard**: Most popular orchestration platform

**Alternatives Considered**:

- Docker Swarm: Simpler but less features
- AWS ECS: Vendor lock-in
- Manual VM management: Too much operational overhead

**Trade-offs**:

- ✅ Pro: Production-ready, scalable, self-healing
- ✅ Pro: Industry standard with strong community
- ❌ Con: Complex to learn initially
- ❌ Con: Overkill for very small projects

---

### Decision: GitHub Actions for CI/CD

**Decision**: Use GitHub Actions for CI/CD pipeline

**Rationale**:

- **Integrated**: Built into GitHub (where code is hosted)
- **Free Tier**: Sufficient for most projects
- **YAML Configuration**: Easy to version control
- **Marketplace**: Many pre-built actions available
- **Matrix Builds**: Test across multiple environments easily

**Pipeline Stages**:

1. **Lint**: ESLint, Prettier
2. **Test**: Unit and integration tests
3. **Build**: Docker images
4. **Deploy**: To Kubernetes cluster

**Alternatives Considered**:

- Jenkins: Requires separate server and maintenance
- GitLab CI: Would require migrating from GitHub
- CircleCI: Additional cost and complexity

**Trade-offs**:

- ✅ Pro: Integrated, free, easy to use
- ✅ Pro: Good documentation and community
- ❌ Con: GitHub lock-in (mitigated by standard YAML)

---

## Security Decisions

### Decision: JWT for Authentication

**Decision**: Use JSON Web Tokens (JWT) for authentication

**Rationale**:

- **Stateless**: No server-side session storage required
- **Scalable**: Works well in distributed systems
- **Self-contained**: Token contains user information
- **Cross-domain**: Works across different domains
- **Industry Standard**: Well-understood and supported

**Implementation**:

- Access token: Short-lived (15 minutes)
- Refresh token: Long-lived (7 days), stored in httpOnly cookie
- Token stored in Redis for invalidation support

**Alternatives Considered**:

- Session-based: Requires sticky sessions, less scalable
- OAuth 2.0 only: Overkill for this use case

**Trade-offs**:

- ✅ Pro: Scalable and stateless
- ✅ Pro: Good for microservices
- ❌ Con: Cannot invalidate immediately (mitigated with Redis blacklist)
- ❌ Con: Larger than session IDs

---

### Decision: bcrypt for Password Hashing

**Decision**: Use bcrypt for password hashing

**Rationale**:

- **Industry Standard**: Proven and battle-tested
- **Adaptive**: Can increase rounds as hardware improves
- **Salt Included**: Automatic per-password salting
- **Slow by Design**: Resistant to brute-force attacks

**Configuration**:

- 10 salt rounds (good balance of security and performance)
- Passwords hashed before database storage
- Never log or transmit passwords in plain text

**Alternatives Considered**:

- SHA-256: Too fast, not suitable for passwords
- Argon2: Newer but bcrypt is more proven
- PBKDF2: Good but bcrypt is simpler

**Trade-offs**:

- ✅ Pro: Excellent security for passwords
- ✅ Pro: Industry standard
- ❌ Con: Slower than simple hashing (intentional feature)

---

### Decision: HTTPS Everywhere

**Decision**: Enforce HTTPS for all connections

**Rationale**:

- **Encryption**: Protects data in transit
- **Authentication**: Verifies server identity
- **SEO**: Google ranks HTTPS sites higher
- **Trust**: Users trust sites with the lock icon

**Implementation**:

- TLS 1.2+ only (no older versions)
- HTTP to HTTPS redirect
- HSTS header (force HTTPS)
- Certificate from Let's Encrypt (free, automated)

**Trade-offs**:

- ✅ Pro: Essential security measure
- ✅ Pro: Free certificates available
- ❌ Con: Minimal performance overhead (negligible with modern hardware)

---

### Decision: Rate Limiting

**Decision**: Implement API rate limiting

**Rationale**:

- **DDoS Protection**: Prevent abuse and attacks
- **Fair Usage**: Ensure resources available for all users
- **Cost Control**: Limit resource consumption
- **API Stability**: Prevent overload

**Configuration**:

- 100 requests per minute per IP address
- Higher limits for authenticated users
- Redis for distributed rate limiting
- Exponential backoff on limit exceeded

**Trade-offs**:

- ✅ Pro: Protects system from abuse
- ✅ Pro: Ensures fair resource usage
- ❌ Con: May inconvenience legitimate heavy users
- ❌ Con: Requires monitoring to tune limits

---

## Testing Decisions

### Decision: Jest for Testing Framework

**Decision**: Use Jest for unit and integration testing

**Rationale**:

- **Zero Config**: Works out of the box
- **Fast**: Parallelizes test runs
- **Snapshot Testing**: UI component testing
- **Mocking**: Built-in mocking capabilities
- **Code Coverage**: Integrated coverage reports

**Test Strategy**:

- Unit tests: 70% coverage minimum
- Integration tests: Critical paths
- E2E tests: Key user journeys

**Alternatives Considered**:

- Mocha + Chai: More configuration required
- Jasmine: Less popular in React ecosystem

**Trade-offs**:

- ✅ Pro: Excellent DX, fast, feature-rich
- ✅ Pro: Standard in React ecosystem
- ❌ Con: Can be slower for very large test suites

---

## Future Decisions to Make

As the project grows, we'll need to decide on:

1. **GraphQL vs REST**: Consider migrating to GraphQL for flexible querying
2. **Microservices**: When to split monolith into services
3. **Message Queue**: RabbitMQ vs Kafka vs AWS SQS
4. **Monitoring**: DataDog vs New Relic vs Prometheus/Grafana
5. **Feature Flags**: LaunchDarkly vs custom solution
6. **A/B Testing**: Optimizely vs custom implementation

---

## Decision Log

| Date    | Decision             | Author   | Status         |
| ------- | -------------------- | -------- | -------------- |
| 2024-01 | React + TypeScript   | Mark Lau | ✅ Implemented |
| 2024-01 | Node.js + Express    | Mark Lau | ✅ Implemented |
| 2024-02 | PostgreSQL + Redis   | Mark Lau | ✅ Implemented |
| 2024-02 | Docker + Kubernetes  | Mark Lau | ✅ Implemented |
| 2024-03 | JWT Authentication   | Mark Lau | ✅ Implemented |
| 2024-04 | GitHub Actions CI/CD | Mark Lau | ✅ Implemented |

---

**How to Use This Document**:

- Review decisions before implementing new features
- Update this document when making new technical decisions
- Reference this when onboarding new team members
- Revisit decisions periodically as project evolves

**Last Updated**: December 2025  
**Maintained By**: Mark Lau
