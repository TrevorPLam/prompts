# Prompt Library Index

This document provides a comprehensive overview of all rules, workflows, and analysis documents in this prompt library, organized by category and purpose.

## Overview

This prompt library contains **69 rules** and **9 workflows** covering security, performance, code quality, infrastructure, and operational standards. It is designed for cross-platform use with Cursor IDE (`.cursor/rules/` .mdc files and `.cursor/workflows/` .md files) and Windsurf IDE (`.windsurf/rules/` and `.windsurf/workflows/` .md files). A **.prompts/** directory holds **77 analysis documents** (per-rule analyses and domain summaries) for audits and codebase reviews.

## Workspace Structure

| Location | Contents | Count |
|----------|----------|-------|
| `.cursor/rules/` | Cursor rule files (`.mdc`) | 69 |
| `.cursor/workflows/` | Cursor workflow procedures (`.md`) | 9 |
| `.windsurf/rules/` | Windsurf rule files (`.md`) | 69 |
| `.windsurf/workflows/` | Windsurf workflow procedures (`.md`) | 9 |
| `.prompts/` | Analysis prompts and domain summaries (`.md`) | 77 |
| Root | `INDEX.md` (this index), `README.md` | — |
| `scripts/` | `check-rule-sync.js` (rule name parity check) | — |

- **Rules**: Same rule set in two formats—Windsurf (primary) and Cursor (compatibility). Run `node scripts/check-rule-sync.js` to verify name parity.
- **Workflows**: Step-by-step procedures for debugging, PR review, launch checklists, AI security review, and performance optimization. Same 9 workflows in `.cursor/workflows/` and `.windsurf/workflows/`.
- **Analysis documents**: Per-rule analysis prompts (`*-analysis.md`) plus domain summaries (e.g. `security-analysis.md`, `comprehensive-analysis.md`) for conducting codebase audits.

---

## Rules by Category

### 🔒 Security & Authentication

#### **accessibility-standards.md** (2,291 bytes)
**Scope**: Frontend accessibility compliance and WCAG standards
- Enforces semantic HTML roles for interactive elements
- Mandates descriptive alt text for images
- Requires proper ARIA attributes and keyboard navigation
- Ensures WCAG AA color contrast standards
- Covers form label associations and focus management
- **Analysis**: `.prompts/accessibility-standards-analysis.md`

#### **auth-standards.md** (1,933 bytes)
**Scope**: Authentication, authorization, and session security
- Resource ownership verification for user data APIs
- Role-based access control for admin routes
- OAuth security with PKCE flow and state validation
- Secure session cookie configuration (HttpOnly, Secure, SameSite)
- JWT token rotation and short-lived access tokens
- Email verification for account linking
- **Analysis**: `.prompts/auth-standards-analysis.md`

#### **input-validation.md** (2,449 bytes)
**Scope**: Input validation and sanitization security
- Schema validation using Zod for all user inputs
- XSS prevention through HTML sanitization
- File upload security with magic number validation
- Prototype pollution prevention
- DoS attack prevention with input limits
- User-friendly error messages without internal details
- **Analysis**: `.prompts/input-validation-analysis.md`

#### **security-headers.md** (2,553 bytes)
**Scope**: HTTP security headers and CORS configuration
- Content Security Policy (CSP) with strict whitelists
- X-Frame-Options to prevent clickjacking
- X-Content-Type-Options for MIME-type protection
- Strict-Transport-Security (HSTS) for HTTPS
- Specific CORS origin configuration
- Referrer-Policy for data leakage prevention
- **Analysis**: `.prompts/security-headers-analysis.md`

#### **upload-security.md** (2,121 bytes)
**Scope**: File upload security and validation
- File type validation using magic numbers
- SVG sanitization for XSS prevention
- File size limitations and EXIF data stripping
- Randomized filenames with UUID
- Secure storage with access controls
- Malware scanning integration
- **Analysis**: `.prompts/upload-security-analysis.md`

---

### ⚡ Performance & Optimization

#### **backend-performance.md** (1,880 bytes)
**Scope**: Backend latency optimization and caching strategies
- Redis/Next.js Data Cache implementation
- Cache-Control headers for public endpoints
- Fallback mechanisms for cache failures
- Deterministic cache key scoping
- External API timeout configurations
- Cache invalidation on data mutations
- **Analysis**: `.prompts/backend-performance-analysis.md`

#### **frontend-performance.md** (2,017 bytes)
**Scope**: Frontend performance and Core Web Vitals optimization
- Tree-shaking and lazy loading for heavy libraries
- Framework-optimized image components usage
- Image dimension specification for CLS prevention
- Priority image loading for LCP improvement
- Asynchronous script loading strategies
- Font optimization with display swap
- **Analysis**: `.prompts/frontend-performance-analysis.md`

---

### 🏗️ Infrastructure & DevOps

#### **docker-standards.md** (2,999 bytes)
**Scope**: Docker containerization and security best practices
- Specific version tags for base images (no latest tags)
- Non-root user creation with minimal permissions
- Multi-stage builds for image size optimization
- Health check implementation for container monitoring
- Environment variable injection for secrets (no hardcoding)
- .dockerignore configuration for build optimization
- Resource limits in docker-compose for resource management
- **Analysis**: `.prompts/docker-standards-analysis.md`

#### **cloud-native-standards.md** (3,247 bytes)
**Scope**: Cloud Native and Kubernetes standards (NEW 2026)
- Resource requests and limits for all containers
- Health checks (liveness and readiness probes)
- Image tags with digest pinning for reproducible deployments
- Secrets management using Kubernetes secrets
- Network policies and security contexts
- Replica sets and anti-affinity rules for high availability
- Rolling update strategies with pod disruption budgets
- Infrastructure as code with proper version control
- **Analysis**: `.prompts/cloud-native-standards-analysis.md`

#### **environment-configuration.md** (1,395 bytes)
**Scope**: Environment variable management and configuration
- Environment-specific configuration separation
- Secret management best practices
- Configuration validation on startup
- Development/production parity
- Environment variable type safety
- **Analysis**: `.prompts/environment-configuration-analysis.md`

---

### 💾 Data & Database

#### **database-schema-integrity.md** (1,721 bytes)
**Scope**: Database schema design and migration safety
- Backward-compatible migration requirements
- Data drift handling between deployments
- Referential integrity with foreign keys
- Soft-delete patterns for critical data
- Connection pooling for serverless environments
- Prisma configuration best practices
- **Analysis**: `.prompts/database-schema-integrity-analysis.md`

---

### 🔧 Code Quality & Standards

#### **typescript-standards.md** (1,701 bytes)
**Scope**: TypeScript strictness and error boundary implementation
- Strict TypeScript configuration enforcement
- Prohibition of explicit/implicit any types
- Runtime validation with Zod over type assertions
- Null safety with optional chaining
- Error boundary implementation for React segments
- Promise handling and floating promise prevention
- **Analysis**: `.prompts/typescript-standards-analysis.md`

#### **architectural-hygiene.md** (1,592 bytes)
**Scope**: Code architecture and maintainability standards
- Separation of concerns enforcement
- Dependency injection patterns
- Module boundary respect
- Circular dependency prevention
- Code organization principles
- **Analysis**: `.prompts/architectural-hygiene-analysis.md`

#### **documentation-hygiene.md** (1,465 bytes)
**Scope**: Documentation standards and maintenance
- README completeness requirements
- Inline documentation accuracy
- API documentation generation
- Code comment standards
- Documentation update processes
- **Analysis**: `.prompts/documentation-hygiene-analysis.md`

#### **dependency-management.md** (1,330 bytes)
**Scope**: Package dependency security and maintenance
- Dependency vulnerability scanning and patching
- License compliance checking for open-source packages
- Unused dependency identification and removal
- Version pinning strategies for reproducible builds
- Supply chain security and provenance tracking
- **Analysis**: `.prompts/dependency-management-analysis.md`

#### **supply-chain-security.md** (3,481 bytes)
**Scope**: Supply Chain Security and dependency management (NEW 2026)
- Software Bill of Materials (SBOM) generation for builds
- Automated vulnerability scanning with Snyk/Dependabot
- Dependency pinning with exact versions in lock files
- Signed commits and signature verification for repositories
- Dependency allowlists and suspicious package blocking
- Container image scanning for vulnerabilities
- Artifact provenance tracking and verification
- Build tool and CI/CD pipeline security monitoring
- **Analysis**: `.prompts/supply-chain-security-analysis.md`

---

### 🚀 API & Backend Standards

#### **api-standards.md** (1,028 bytes)
**Scope**: REST API design and implementation standards
- HTTP method usage conventions (GET, POST, PUT, DELETE)
- Standard JSON envelope responses ({ data, error, meta })
- Appropriate HTTP status codes (200, 201, 400, 401, 403, 404, 500)
- Pagination implementation for collections and lists
- API versioning strategies and backward compatibility
- **Analysis**: `.prompts/api-standards-analysis.md`

#### **api-security.md** (2,941 bytes)
**Scope**: API security and rate limiting standards (NEW 2026)
- API rate limiting with user-specific and endpoint-specific limits
- API key authentication with rotation and revocation
- Request validation using schemas to prevent malicious requests
- CORS policies with specific allowed origins and methods
- API versioning strategies for backward compatibility
- Request/response logging for security monitoring
- Web application firewall (WAF) rules for attack patterns
- API discovery with OpenAPI/Swagger documentation
- **Analysis**: `.prompts/api-security-analysis.md`

#### **query-architecture.md** (1,814 bytes)
**Scope**: Database query optimization and architecture
- N+1 query prevention
- Index optimization strategies
- Query performance monitoring
- Database connection management
- Query result caching
- **Analysis**: `.prompts/query-architecture-analysis.md`

#### **background-jobs.md** (1,927 bytes)
**Scope**: Background job processing and queue management
- Redis queue configuration over setTimeout
- Exponential backoff retry logic
- Dead letter queue implementation
- Webhook async processing
- Idempotency key usage
- **Analysis**: `.prompts/background-jobs-analysis.md`

---

### 🎨 Frontend & UI Standards

#### **state-management.md** (1,339 bytes)
**Scope**: Frontend state management patterns and best practices
- State management library selection
- Component state vs global state
- State synchronization patterns
- Performance optimization for state updates
- Debugging state management
- **Analysis**: `.prompts/state-management-analysis.md`

#### **styling-architecture.md** (1,033 bytes)
**Scope**: CSS and styling architecture standards
- CSS-in-JS vs utility classes
- Design system implementation
- Responsive design patterns
- Performance optimization for styles
- CSS organization and naming
- **Analysis**: `.prompts/styling-architecture-analysis.md`

#### **i18n-standards.md** (1,940 bytes)
**Scope**: Internationalization and localization standards
- Text externalization requirements
- Date/time formatting standards
- Currency and number formatting
- RTL language support
- Translation key organization
- **Analysis**: `.prompts/i18n-standards-analysis.md`

#### **seo-social-standards.md** (1,718 bytes)
**Scope**: SEO optimization and social media integration
- Meta tag implementation
- Open Graph and Twitter Card setup
- Structured data implementation
- Sitemap generation
- Social sharing optimization
- **Analysis**: `.prompts/seo-social-standards-analysis.md`

---

### 🧪 Testing & Quality Assurance

#### **automated-testing.md** (1,980 bytes)
**Scope**: Automated testing strategies and implementation
- Unit testing coverage requirements
- Integration testing patterns
- E2E testing implementation
- Test data management
- CI/CD testing integration
- **Analysis**: `.prompts/automated-testing-analysis.md`

#### **e2e-testing.md** (1,616 bytes)
**Scope**: End-to-end testing standards and practices
- Critical user journey coverage
- Test environment setup
- Browser compatibility testing
- Performance testing integration
- Visual regression testing
- **Analysis**: `.prompts/e2e-testing-analysis.md`

---

### 📊 Analytics & Monitoring

#### **analytics-tracking.md** (1,612 bytes)
**Scope**: Analytics implementation and tracking standards
- Event tracking implementation for user behavior
- Funnel analytics setup for conversion tracking
- UTM parameter handling for campaign tracking
- Privacy compliance for analytics data collection
- Dashboard configuration for business intelligence
- **Analysis**: `.prompts/analytics-tracking-analysis.md`

#### **health-monitoring.md** (1,351 bytes)
**Scope**: Application health monitoring and alerting
- Health check endpoint implementation for uptime
- Performance monitoring setup for application metrics
- Error tracking configuration for debugging
- Uptime monitoring for service availability
- Alert threshold configuration for proactive monitoring
- **Analysis**: `.prompts/health-monitoring-analysis.md`

#### **observability-monitoring.md** (3,847 bytes)
**Scope**: Observability and monitoring standards (NEW 2026)
- Structured logging with correlation IDs for distributed tracing
- OpenTelemetry instrumentation for metrics, traces, and logs
- Key performance indicators (KPIs) and SLOs definition
- Error tracking with stack traces and user impact assessment
- Alerting rules with thresholds and escalation policies
- External dependency monitoring with circuit breakers
- Distributed tracing for API calls and database queries
- Business metrics tracking for user behavior and conversion
- Log aggregation with retention policies and search indexes
- **Analysis**: `.prompts/observability-monitoring-analysis.md`

#### **logging-strategy.md** (1,149 bytes)
**Scope**: Logging implementation and management
- Structured logging standards with proper formatting
- Log level usage guidelines (DEBUG, INFO, WARN, ERROR)
- Sensitive data exclusion from logs
- Log aggregation setup with ELK stack or similar
- Debug logging practices for troubleshooting
- **Analysis**: `.prompts/logging-strategy-analysis.md`

---

### 🔐 Secret Management

#### **secret-management.md** (1,174 bytes)
**Scope**: Secret handling and security practices
- Environment variable usage
- Secret rotation policies
- Access control for secrets
- Audit trail implementation
- Backup and recovery procedures
- **Analysis**: `.prompts/secret-management-analysis.md`

---

### 📱 Mobile Development

#### **mobile-development.md** (3,127 bytes)
**Scope**: React Native and mobile development standards (NEW 2026)
- Platform-specific code separation and conditional imports
- Bundle size optimization with code splitting and lazy loading
- Memory management and leak prevention in components
- Offline support with data synchronization and conflict resolution
- Push notification handling with user consent management
- Deep linking implementation with route validation
- Biometric authentication and secure storage for sensitive data
- Performance optimization with flat lists and image optimization
- Accessibility support with screen reader compatibility
- Background processing and task scheduling
- **Analysis**: `.prompts/mobile-development-analysis.md`

### ⚡ Edge Computing

#### **edge-computing.md** (3,481 bytes)
**Scope**: Edge computing and CDN standards (NEW 2026)
- Edge functions for compute-intensive operations near users
- CDN caching strategies with proper headers and invalidation
- Edge-side rendering for dynamic content distribution
- Edge runtime compatibility and Node.js API avoidance
- Error handling and fallback mechanisms for edge functions
- Edge caching for static assets with version-based busting
- Edge-side request routing and A/B testing capabilities
- Monitoring and logging for edge functions and CDN performance
- Security headers and rate limiting at the edge level
- Edge-side personalization and localization based on geography
- **Analysis**: `.prompts/edge-computing-analysis.md`

### 🏛️ Governance & Compliance

#### **compliance-governance.md** (3,247 bytes)
**Scope**: Compliance and regulatory standards (NEW 2026)
- GDPR compliance with data subject rights and consent management
- Data retention policies and automated deletion of expired data
- Privacy by design with data minimization principles
- Audit trails for data access, modifications, and consent changes
- Cookie consent management meeting GDPR/ePrivacy requirements
- Data residency controls for jurisdiction compliance
- Security incident response with breach notification timelines
- Accessibility compliance (WCAG 2.1 AA) for public applications
- Age verification and parental controls for minor-targeting apps
- **Analysis**: `.prompts/compliance-governance-analysis.md`

#### **nextjs-architecture.md** (2,047 bytes)
**Scope**: Next.js application architecture and best practices
- App Router conventions
- Data fetching patterns
- Server components usage
- Static generation strategies
- Middleware implementation
- **Analysis**: `.prompts/nextjs-architecture-analysis.md`

#### **nextjs-security.md** (2,004 bytes)
**Scope**: Next.js-specific security considerations
- Server actions security
- Route protection patterns
- API route security
- Static asset protection
- Serverless security practices
- **Analysis**: `.prompts/nextjs-security-analysis.md`

---

### 🤖 AI & LLM Integration

#### **llm-integration.md** (1,559 bytes)
**Scope**: Large Language Model integration standards
- Prompt injection defenses and input sanitization
- API key security with proper rotation and access logging
- Output validation and content filtering
- Rate limiting and cost controls for budget management
- Caching for repeated queries to reduce costs
- Fallback mechanisms for service unavailability
- Data privacy compliance for third-party AI services
- **Analysis**: `.prompts/llm-integration-analysis.md`

#### **ai-agent-security.md** (2,847 bytes)
**Scope**: AI Agent and Agentic Systems security (NEW 2026)
- Prompt injection defenses using advanced techniques
- Tool usage validation with sandboxed execution
- Output validation to prevent data exfiltration
- Rate limiting and cost controls for agent operations
- Agent capability scoping to prevent excessive agency
- Comprehensive audit logging for agent decisions
- Human-in-the-loop controls for high-risk operations
- System prompt protection and configuration security
- **Analysis**: `.prompts/ai-agent-security-analysis.md`

---

### 🏗️ Microservices Architecture

#### **microservices-architecture.md** (3,720 bytes)
**Scope**: Microservices Architecture and Domain-Driven Design Standards (NEW 2026)
- Proper service decomposition using Domain-Driven Design (DDD) with bounded contexts
- Single responsibility principle for each microservice aligned with business capabilities
- API-first design with contract-based development using OpenAPI/Swagger specifications
- Database-per-service pattern with separate databases for each service
- Asynchronous communication using message brokers for inter-service communication
- Stateless services with externalized state using databases or caches
- Service discovery and registration mechanisms for microservice communication
- Circuit breakers, retries, and timeouts for resilience patterns
- Distributed tracing and correlation IDs for request tracking
- Independent deployability with separate CI/CD pipelines
- **Analysis**: `.prompts/microservices-architecture-analysis.md`

#### **service-mesh.md** (3,460 bytes)
**Scope**: Service Mesh and Traffic Management Standards (NEW 2026)
- Service mesh configuration for traffic management and security
- mTLS (mutual TLS) for all inter-service communication
- Traffic splitting and canary deployments for safe rollouts
- Circuit breaking and outlier detection for resilience
- Observability with distributed tracing and metrics collection
- Retry policies and timeouts for service communication
- Access control with service-to-service authentication
- Ingress/egress gateway configuration for edge traffic
- Health checks and readiness probes for service mesh endpoints
- Traffic mirroring for testing and debugging
- **Analysis**: `.prompts/service-mesh-analysis.md`

#### **event-driven-architecture.md** (5,120 bytes)
**Scope**: Event-Driven Architecture and CQRS Standards (NEW 2026)
- Event sourcing with immutable event logs for aggregate changes
- Command and query responsibilities separation using CQRS pattern
- Immutable events containing all necessary data for replay
- Event versioning and schema evolution strategies
- Message brokers with proper durability and ordering guarantees
- Idempotent event handlers to prevent duplicate processing
- Eventual consistency between command and query models
- Event replay and snapshot strategies for performance optimization
- Dead letter queues for failed message processing
- Correlation IDs and causation tracking for event chains
- **Analysis**: `.prompts/event-driven-architecture-analysis.md`

#### **distributed-data.md** (7,520 bytes)
**Scope**: Distributed Data Management and Polyglot Persistence Standards (NEW 2026)
- Database-per-service pattern with separate databases for each microservice
- Appropriate database types based on data access patterns (SQL vs NoSQL)
- Data consistency patterns (eventual consistency for distributed data)
- Connection pooling and database resource management
- Database migration strategies for distributed databases
- No direct cross-service database access (use APIs or events)
- Data synchronization and conflict resolution strategies
- Database backup and disaster recovery procedures
- Database monitoring and performance optimization
- Data privacy and compliance in distributed data stores
- **Analysis**: `.prompts/distributed-data-analysis.md`

---

### ⛓️ Web3 & Blockchain Development

#### **web3-security.md** (4,800 bytes)
**Scope**: Web3 Security and Smart Contract Standards (NEW 2026)
- Smart contract security patterns including reentrancy protection and overflow checks
- Established libraries like OpenZeppelin for common functionality (ERC20, ERC721, access control)
- Proper access control with role-based permissions for contract functions
- Safe external calls with checks-effects-interactions pattern
- Input validation and sanitization for all contract functions
- Gas optimization to prevent DoS attacks and high transaction costs
- Event logging for transparency and off-chain integration
- Upgradeable contracts safely using proxy patterns when needed
- Oracle security for external data feeds
- Comprehensive smart contract testing including edge cases and attack vectors
- **Analysis**: `.prompts/web3-security-analysis.md`

#### **blockchain-architecture.md** (6,400 bytes)
**Scope**: Blockchain Architecture and Modular Systems Standards (NEW 2026)
- Modular blockchain architecture separating consensus, execution, and data availability layers
- Appropriate rollup strategies (optimistic vs ZK) based on use case requirements
- Cross-chain communication using secure bridges and relays
- Data availability verification for off-chain data storage
- Validator selection and staking mechanisms
- Gas fee optimization and transaction batching
- State management and pruning strategies
- Network synchronization and peer discovery
- Cryptographic security for consensus mechanisms
- Monitoring and alerting for blockchain infrastructure
- **Analysis**: `.prompts/blockchain-architecture-analysis.md`

#### **defi-standards.md** (7,200 bytes)
**Scope**: DeFi Protocol and Financial Standards (NEW 2026)
- Smart contract security for financial operations including overflow/underflow protection
- Precise decimal arithmetic for financial calculations (not floating point)
- Oracle security with price feed validation and delay mechanisms
- Slippage protection and maximum loss parameters for trades
- Liquidity pool management with impermanent loss calculations
- Governance mechanisms for protocol parameter changes
- Audit trails and event logging for all financial operations
- Emergency pause mechanisms and circuit breakers
- Yield farming calculations with APY/APR transparency
- Risk management and position monitoring systems
- **Analysis**: `.prompts/defi-standards-analysis.md`

#### **nft-standards.md** (7,560 bytes)
**Scope**: NFT Standards and Marketplace Integration (NEW 2026)
- Proper ERC-721 or ERC-1155 standards for NFT contracts
- Metadata standards following ERC-721 Metadata or OpenSea standards
- Royalty standards using EIP-2981 for creator compensation
- Access control for minting and transfer operations
- Gas optimization for batch operations like minting multiple NFTs
- IPFS integration for decentralized metadata storage
- Marketplace integration with standardized listing and trading interfaces
- Event logging for transparency and off-chain indexing
- Rarity and attribute validation for NFT collections
- Security against common NFT vulnerabilities like reentrancy and approval exploits
- **Analysis**: `.prompts/nft-standards-analysis.md`

---

### 🚀 Platform Engineering

#### **platform-engineering.md** (8,960 bytes)
**Scope**: Platform Engineering and Internal Developer Platform Standards (NEW 2026)
- Platform as a product mindset with user experience focus for developers
- Self-service capabilities for common developer workflows
- Golden paths for common deployment patterns and architectures
- Abstraction of infrastructure complexity from developers
- Observability and monitoring for platform services
- Governance and compliance controls at platform level
- Documentation and onboarding for platform capabilities
- Feedback loops and continuous improvement mechanisms
- Security boundaries and access controls for platform services
- Cost management and resource optimization at platform level
- **Analysis**: `.prompts/platform-engineering-analysis.md`

#### **gitops-standards.md** (5,920 bytes)
**Scope**: GitOps and Progressive Delivery Standards (NEW 2026)
- GitOps workflows with declarative configuration management
- All infrastructure and application configurations stored in Git
- Automated deployment pipelines with Git as the source of truth
- Progressive delivery strategies (canary, blue-green, feature flags)
- Rollback mechanisms and automated recovery procedures
- Secrets management in GitOps workflows (never store secrets in Git)
- Drift detection and automated reconciliation
- Audit trails and change tracking for all deployments
- Multi-environment GitOps strategies (dev, staging, prod)
- Compliance and security scanning in GitOps pipelines
- **Analysis**: `.prompts/gitops-standards-analysis.md`

#### **chaos-engineering.md** (4,840 bytes)
**Scope**: Chaos Engineering and Resilience Testing Standards (NEW 2026)
- Chaos engineering experiments to test system resilience
- Chaos experiments conducted in non-production environments first
- Blast radius controls for chaos experiments
- Monitoring and alerting during chaos experiments
- Automated chaos experiments integrated into CI/CD pipelines
- Game days exercises for team training
- Rollback and recovery procedures tested
- Fault injection mechanisms for various failure modes
- Documentation of chaos experiments and results analysis
- Steady-state metrics and hypothesis validation
- **Analysis**: `.prompts/chaos-engineering-analysis.md`

#### **multi-cloud.md** (5,760 bytes)
**Scope**: Multi-Cloud and Cross-Cloud Deployment Standards (NEW 2026)
- Cloud-agnostic architecture to avoid vendor lock-in
- Multi-cloud networking and connectivity between cloud providers
- Data synchronization and consistency across multiple clouds
- Cost management and optimization across all cloud providers
- Disaster recovery and failover strategies across clouds
- Security and compliance controls consistent across all clouds
- Monitoring and observability across multi-cloud environments
- Identity and access management across multiple cloud providers
- Workload placement and orchestration across clouds
- Governance and policy enforcement across all cloud environments
- **Analysis**: `.prompts/multi-cloud-analysis.md`

---

### ⚡ Real-Time Systems

#### **streaming-architecture.md** (6,400 bytes)
**Scope**: Streaming Architecture and Real-Time Processing Standards (NEW 2026)
- Stream processing architecture with event sourcing patterns
- Message brokers with durability and ordering guarantees
- Backpressure handling to prevent system overload
- Stream processing with exactly-once semantics where required
- Windowing strategies for time-based aggregations
- State management for stream processing applications
- Monitoring and alerting for stream processing pipelines
- Fault tolerance and recovery mechanisms
- Security and encryption for streaming data
- Scalability and partitioning strategies for high throughput
- **Analysis**: `.prompts/streaming-architecture-analysis.md`

#### **real-time-security.md** (6,080 bytes)
**Scope**: Real-Time Security and Stream Processing Security (NEW 2026)
- Authentication and authorization for streaming data producers and consumers
- End-to-end encryption for sensitive streaming data
- Input validation and sanitization for all stream events
- Rate limiting and quota management for stream producers
- Audit logging for all streaming operations
- Data privacy and PII protection in streaming pipelines
- Network security for streaming infrastructure
- Anomaly detection and threat monitoring for streaming data
- Secure key management for stream encryption
- Secure state management for stream processing applications
- **Analysis**: `.prompts/real-time-security-analysis.md`

#### **event-sourcing.md** (7,680 bytes)
**Scope**: Event Sourcing and CQRS Implementation Standards (NEW 2026)
- Event sourcing with immutable event logs for all state changes
- Events containing complete data needed for state reconstruction
- Event versioning and schema evolution strategies
- Event storage with append-only semantics and durability guarantees
- Snapshot strategies for performance optimization
- Event replay and time-travel capabilities
- Event serialization and deserialization with backward compatibility
- Event metadata and correlation tracking
- Event deletion and GDPR compliance for sensitive data
- Event consistency and ordering guarantees
- **Analysis**: `.prompts/event-sourcing-analysis.md`

---

### 🤖 Advanced AI/ML Operations

#### **mlops-standards.md** (6,400 bytes)
**Scope**: MLOps and Production Machine Learning Standards (NEW 2026)
- Model versioning and registry for all ML models in production
- Data validation and preprocessing pipelines with feature stores
- Model monitoring for performance drift and data drift detection
- A/B testing and canary deployments for model rollouts
- Model explainability and interpretability for compliance
- Training pipeline automation with reproducible builds
- Model serving with autoscaling and load balancing
- Data privacy and bias detection in ML pipelines
- Model rollback and disaster recovery procedures
- Cost management for ML infrastructure and model serving
- **Analysis**: `.prompts/mlops-standards-analysis.md`

#### **ml-pipeline-security.md** (7,200 bytes)
**Scope**: ML Pipeline Security and Model Validation Standards (NEW 2026)
- Data poisoning detection and prevention in ML pipelines
- Model validation with adversarial testing and robustness checks
- Input sanitization and validation for ML inference endpoints
- Model integrity verification and tamper detection
- Access control for model training and deployment operations
- Audit logging for all ML pipeline operations
- Privacy preservation techniques like differential privacy
- Model watermarking for intellectual property protection
- Secure model aggregation for federated learning
- Explainability and transparency for regulatory compliance
- **Analysis**: `.prompts/ml-pipeline-security-analysis.md`

#### **feature-engineering.md** (7,520 bytes)
**Scope**: Feature Engineering and Data Pipeline Standards (NEW 2026)
- Feature validation and schema enforcement for all features
- Feature versioning and backward compatibility in feature stores
- Data drift detection and feature monitoring pipelines
- Feature freshness and staleness management
- Feature transformation and preprocessing consistency
- Feature lineage and metadata tracking
- Feature access controls and data privacy compliance
- Feature quality metrics and data quality monitoring
- Feature caching and performance optimization
- Feature documentation and business context tracking
- **Analysis**: `.prompts/feature-engineering-analysis.md`

#### **model-monitoring.md** (7,680 bytes)
**Scope**: Model Monitoring and Explainability Standards (NEW 2026)
- Model performance monitoring with accuracy, precision, recall, and F1 metrics
- Data drift detection with statistical tests and visualization
- Model explainability using SHAP, LIME, or similar techniques
- Bias detection and fairness monitoring across protected attributes
- Model interpretability for regulatory compliance (GDPR, CCPA)
- Anomaly detection for model predictions and input data
- Alerting and incident response for model degradation
- Model version comparison and A/B testing capabilities
- Cost monitoring for model inference and maintenance
- User feedback collection and model improvement loops
- **Analysis**: `.prompts/model-monitoring-analysis.md`

---

### 🔐 Zero Trust Architecture

#### **zero-trust-network.md** (6,400 bytes)
**Scope**: Zero Trust Network and Micro-Segmentation Standards (NEW 2026)
- Zero trust principles with "never trust, always verify" approach
- Micro-segmentation with granular network policies between all services
- Identity-based access control for all network communications
- Network encryption and mutual TLS for all service-to-service communication
- Continuous monitoring and anomaly detection for network traffic
- Least privilege access with just-in-time access provisioning
- Device posture assessment and compliance verification
- Network segmentation with east-west traffic controls
- Session management with short-lived tokens and continuous re-authentication
- Threat detection and automated response for network security incidents
- **Analysis**: `.prompts/zero-trust-network-analysis.md`

#### **decentralized-identity.md** (7,200 bytes)
**Scope**: Decentralized Identity and Verifiable Credentials Standards (NEW 2026)
- DID (Decentralized Identifier) resolution and validation
- Verifiable credentials following W3C VC standards with proper cryptographic signatures
- Credential presentation and verification workflows
- DID methods support (did:ethr, did:web, did:key, etc.)
- Key management for DID controllers and credential issuers
- Credential revocation and status checking mechanisms
- Privacy-preserving credential sharing with selective disclosure
- Credential schema validation and type checking
- Audit logging for all identity and credential operations
- GDPR and privacy regulations compliance for identity data
- **Analysis**: `.prompts/decentralized-identity-analysis.md`

#### **privacy-enhancing-tech.md** (7,680 bytes)
**Scope**: Privacy-Enhancing Technologies and Data Protection Standards (NEW 2026)
- Differential privacy with epsilon-delta privacy guarantees
- Homomorphic encryption for secure computation on encrypted data
- Secure multi-party computation for collaborative analytics
- Zero-knowledge proofs for privacy-preserving verification
- Data anonymization and pseudonymization techniques
- Privacy budgeting and tracking for differential privacy
- Secure aggregation for federated learning and analytics
- Privacy-preserving machine learning techniques
- Data minimization and purpose limitation controls
- GDPR, CCPA, and other privacy regulations compliance
- **Analysis**: `.prompts/privacy-enhancing-tech-analysis.md`

---

### 📊 Data Governance

#### **data-governance.md** (8,000 bytes)
**Scope**: Data Governance and Data Quality Standards (NEW 2026)
- Data cataloging with metadata management and business context
- Data lineage tracking with end-to-end data flow visualization
- Data quality monitoring with automated validation rules
- Data classification and sensitivity labeling
- Data retention policies and automated deletion workflows
- Data access controls with role-based permissions
- Data privacy controls with GDPR/CCPA compliance
- Data governance policies with automated enforcement
- Data stewardship workflows and ownership tracking
- Data quality metrics and KPI monitoring dashboards
- **Analysis**: `.prompts/data-governance-analysis.md`

#### **data-privacy-engineering.md** (7,520 bytes)
**Scope**: Data Privacy Engineering and Data Protection Standards (NEW 2026)
- Privacy by design with privacy impact assessments
- Data minimization with purpose limitation controls
- Consent management with granular consent tracking
- Data anonymization with irreversible pseudonymization
- Data subject rights implementation (access, rectification, erasure)
- Cross-border data transfer compliance with adequacy decisions
- Privacy-enhancing technologies integration
- Data breach detection and notification workflows
- Privacy policy enforcement and automated compliance
- Data protection officer (DPO) oversight and reporting
- **Analysis**: `.prompts/data-privacy-engineering-analysis.md`

---

### 🔌 IoT Security

#### **iot-security.md** (6,720 bytes)
**Scope**: IoT Security and Device Management Standards (NEW 2026)
- Device authentication with unique device identities and certificates
- Secure firmware updates with signed packages and rollback protection
- Device-to-device and device-to-cloud communication encryption
- Device lifecycle management from provisioning to decommissioning
- Device monitoring and anomaly detection for security threats
- Secure boot and trusted execution environments
- Device segmentation and network isolation
- Data encryption at rest and in transit for IoT devices
- Vulnerability management and patch management for IoT devices
- Physical security controls for IoT device deployments
- **Analysis**: `.prompts/iot-security-analysis.md`

#### **edge-ai.md** (7,360 bytes)
**Scope**: Edge AI and On-Device Machine Learning Standards (NEW 2026)
- Model optimization for edge devices with quantization and pruning
- On-device inference with memory and compute constraints
- Federated learning with privacy-preserving aggregation
- Model update mechanisms with delta updates and compression
- Edge-to-cloud coordination with fallback mechanisms
- On-device data preprocessing and feature extraction
- Model monitoring and performance optimization on edge devices
- Edge AI security with model protection and secure inference
- Edge AI lifecycle management and version control
- Resource management and power optimization for edge AI
- **Analysis**: `.prompts/edge-ai-analysis.md`

---

### 🔮 Future-Proof Technologies

#### **quantum-computing.md** (8,000 bytes)
**Scope**: Quantum Computing and Post-Quantum Cryptography Standards (NEW 2026)
- Post-quantum cryptographic algorithms for quantum-resistant security
- Quantum algorithm selection with complexity analysis and optimization
- Quantum circuit design with error correction and fault tolerance
- Quantum hardware integration with cloud quantum services
- Quantum-classical hybrid algorithms for practical applications
- Quantum key distribution (QKD) for secure communication
- Quantum simulation and testing environments
- Quantum error mitigation and noise reduction techniques
- Quantum resource management and qubit optimization
- Quantum security threat modeling and migration planning
- **Analysis**: `.prompts/quantum-computing-analysis.md`

#### **ar-vr-development.md** (7,520 bytes)
**Scope**: AR/VR Development and Spatial Computing Standards (NEW 2026)
- WebXR API integration with browser compatibility checks
- Spatial tracking and environment understanding for AR applications
- Performance optimization for 60+ FPS rendering on mobile devices
- Hand tracking and gesture recognition for natural interactions
- 3D asset optimization with compression and LOD management
- Spatial audio positioning and audio context management
- Cross-platform compatibility for ARCore, ARKit, and WebXR
- Accessibility features for VR/AR applications
- Motion sickness prevention and comfort settings
- Security and privacy for camera/microphone permissions
- **Analysis**: `.prompts/ar-vr-development-analysis.md`

#### **advanced-automation.md** (7,840 bytes)
**Scope**: Advanced Automation and Autonomous Systems Standards (NEW 2026)
- Autonomous decision-making with ethical constraints and safety boundaries
- Human-in-the-loop controls with override mechanisms
- Sensor fusion and environmental perception systems
- Fail-safe mechanisms and emergency stop procedures
- Explainable AI for autonomous system decisions
- Continuous learning with safe exploration policies
- Multi-agent coordination and communication protocols
- System resilience and graceful degradation
- Cybersecurity for autonomous systems against adversarial attacks
- Regulatory compliance and certification for autonomous operations
- **Analysis**: `.prompts/advanced-automation-analysis.md`

#### **global-standards.md** (8,160 bytes)
**Scope**: Global Standards and International Compliance Standards (NEW 2026)
- GDPR compliance with data subject rights and privacy by design
- CCPA/CPRA compliance with consumer privacy rights and opt-outs
- ISO 27001 information security management system
- SOC 2 Type II compliance with security controls and attestations
- HIPAA compliance for healthcare data protection
- PCI DSS compliance for payment card industry standards
- Regional compliance (Brazil LGPD, China PIPL, India PDPB)
- Accessibility compliance with WCAG 2.1 and Section 508
- Environmental compliance with carbon footprint tracking
- International data transfer compliance with adequacy decisions
- **Analysis**: `.prompts/global-standards-analysis.md`

---

## Workflows by Category

### 🔍 Debugging & Troubleshooting

#### **debug-workflow.md** (3,911 bytes)
**Scope**: Systematic bug debugging and resolution process
- Problem understanding and information gathering
- Source location and error analysis
- Issue isolation and test case creation
- Root cause investigation techniques
- Fix implementation and verification
- Common debugging patterns and tools

### 📋 Code Review Process

#### **pr-review-workflow.md** (2,707 bytes)
**Scope**: Comprehensive pull request review methodology
- Change analysis and scope assessment
- Rule compliance checking
- Test coverage verification
- Security review procedures
- Performance impact assessment
- Documentation review requirements
- Structured feedback guidelines

### 🚀 Launch Readiness Checklists

#### **business-launch-checklist.md** (1,370 bytes)
**Scope**: Business intelligence readiness for feature launches
- Analytics event instrumentation
- Funnel step definition
- UTM parameter tracking
- Dashboard setup requirements
- Performance monitoring
- Business logic validation
- Compliance checks

#### **database-launch-checklist.md** (1,109 bytes)
**Scope**: Database readiness for production deployments
- Migration safety verification
- Performance optimization
- Backup strategy validation
- Monitoring setup
- Rollback procedures

#### **infrastructure-launch-checklist.md** (1,294 bytes)
**Scope**: Infrastructure readiness for production launches
- Resource allocation verification
- Security configuration
- Monitoring setup
- Backup procedures
- Scaling capabilities

#### **marketing-launch-checklist.md** (869 bytes)
**Scope**: Marketing campaign readiness verification
- Content preparation
- Tracking implementation
- Asset optimization
- Compliance verification

#### **security-launch-checklist.md** (1,445 bytes)
**Scope**: Production hardening and security verification
- File upload security
- Background job configuration
- Integration security
- API key management
- Vulnerability scanning

### 🤖 AI Security & Performance

#### **ai-security-review.md** (4,127 bytes)
**Scope**: AI/LLM security review workflow (NEW 2026)
- Input security assessment and validation
- Model security review and API protection
- Data privacy compliance assessment
- Operational security and monitoring
- Comprehensive testing and validation
- Security checklist with critical issue identification
- Tools and commands for AI security testing
- Documentation requirements and review frequency

#### **performance-optimization.md** (5,247 bytes)
**Scope**: Performance optimization workflow (NEW 2026)
- Performance baseline establishment and measurement
- Frontend optimization with bundle and rendering improvements
- Backend optimization with database and API enhancements
- Infrastructure optimization with CDN and server improvements
- Monitoring and measurement with RUM and synthetic testing
- Performance targets and budgets definition
- Optimization techniques and best practices
- Monitoring, alerting, and review frequency

---

## Analysis Documents (`.prompts/`)

The `.prompts/` directory contains **77 markdown files** used to drive codebase analyses and audits. Use these with an AI or review process to evaluate a codebase against the library’s rules and domains.

### Per-rule analysis prompts (69 files)

One analysis prompt per rule, named `{rule-name}-analysis.md` (e.g. `accessibility-standards-analysis.md`, `api-security-analysis.md`). Each focuses on a single rule’s requirements and how to verify or improve compliance in a codebase.

### Domain and cross-cutting analyses (8 files)

| File | Purpose |
|------|--------|
| `comprehensive-analysis.md` | Holistic multi-dimensional assessment (security, performance, architecture, infrastructure, standards, UX) with risk prioritization and impact analysis |
| `security-analysis.md` | Security-focused audit |
| `performance-analysis.md` | Performance and optimization audit |
| `code-quality-analysis.md` | Code quality and maintainability audit |
| `infrastructure-analysis.md` | Infrastructure and DevOps audit |
| `api-backend-analysis.md` | API and backend standards audit |
| `frontend-ui-analysis.md` | Frontend and UI standards audit |
| `testing-quality-analysis.md` | Testing and QA audit |

---

## File Format Compatibility

### Windsurf IDE (Primary)
- **Location**: `.windsurf/rules/` and `.windsurf/workflows/`
- **Format**: Markdown files with YAML frontmatter
- **Features**: Workflow integration, slash command support

### Cursor IDE (Secondary)
- **Location**: `.cursor/rules/` and `.cursor/workflows/`
- **Format**: Rules as .mdc files; workflows as .md with YAML frontmatter
- **Content**: Same rules and workflows adapted for Cursor IDE
- **Sync check**: Run `node scripts/check-rule-sync.js` to ensure `.cursor/rules/` and `.windsurf/rules/` have the same rule names (see `scripts/README.md`).

---

## Usage Guidelines

1. **Rule Application**: Each rule includes specific file glob patterns for automatic application
2. **Audit Rules**: Mandatory requirements using "MUST" language for enforcement
3. **Examples**: Good and bad code examples for each rule
4. **Cross-Reference**: Rules reference related rules for comprehensive coverage
5. **Workflows**: Step-by-step procedures for complex operations

---

## Maintenance

*Index last updated from full workspace analysis: March 2026.*

This prompt library is actively maintained with:
- Regular updates based on emerging best practices
- Security vulnerability response and 2026 threat landscape adaptation
- Performance optimization updates for modern web standards
- Framework compatibility maintenance (Next.js, React, Node.js)
- Community feedback integration and continuous improvement
- AI/LLM security standards evolution with OWASP GenAI updates
- Cloud native and edge computing best practices
- Mobile development standards for React Native and cross-platform
- Microservices and distributed systems architecture patterns
- Web3 and blockchain development standards
- Platform engineering and DevOps best practices
- Real-time systems and streaming architecture patterns
- Advanced AI/ML operations and MLOps standards
- Zero Trust Architecture and security frameworks
- Data governance and privacy engineering standards
- IoT security and edge AI implementation
- Quantum computing and post-quantum cryptography readiness
- AR/VR development and spatial computing standards
- Advanced automation and autonomous systems guidelines
- Global standards and international compliance frameworks

For questions or contributions, refer to the specific rule files for detailed implementation guidance and examples.
