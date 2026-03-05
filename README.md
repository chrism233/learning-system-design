# System Design & Architecture Portfolio

Learning path for staff+ engineer level system design and architecture skills.

## Overview

Staff engineers are expected to:
- Design large-scale distributed systems
- Make architecture decisions with trade-off analysis
- Lead technical discussions with ADRs
- Evaluate technologies and patterns
- Design for scalability, reliability, and maintainability

## Folder Structure

```
system-design/
├── case-studies/          # Real-world systems analyzed
├── exercises/             # Design problems to solve
├── architecture-katas/    # Group design challenges
├── adrs/                  # Architecture Decision Records
├── capacity-planning/     # Scaling calculations
└── trade-off-analyses/    # Deep dives on technical choices
```

## Learning Path

### Phase 1: Fundamentals (2-3 weeks)
- CAP theorem practical examples
- Consistency models (eventual, strong, causal)
- Distributed consensus (Raft, Paxos)
- Partitioning strategies
- Replication patterns

### Phase 2: Design Exercises (4-6 weeks)
- URL shortener (basic → advanced)
- Twitter/X feed system
- Video streaming platform (Netflix-like)
- Ride-sharing service (Uber-like)
- Distributed cache (Redis-like)
- Message queue (Kafka-like)
- File storage (S3-like)
- Search engine (Elasticsearch-like)

### Phase 3: Advanced Topics (4-6 weeks)
- Multi-region architectures
- Event-driven architectures
- CQRS and Event Sourcing at scale
- Microservices vs Monolith trade-offs
- API gateway patterns
- Service mesh architectures
- Data pipelines and streaming

### Phase 4: Real-World Case Studies (Ongoing)
- Netflix architecture evolution
- Uber's microservices journey
- Slack's real-time messaging
- GitHub's MySQL to Spanner migration
- Discord's message storage (Cassandra → ScyllaDB)
- LinkedIn's Kafka usage
- Airbnb's service-oriented architecture

## Staff-Level Deliverables

### 1. Architecture Decision Records (ADRs)
Document major technical decisions with:
- Context and problem statement
- Options considered
- Decision and rationale
- Consequences (positive and negative)
- Trade-offs analyzed

**Example Template**: `adrs/template.md`

### 2. Technical Design Documents (TDDs)
Detailed designs for complex features:
- Requirements and non-functional requirements
- High-level architecture diagrams
- API contracts
- Data models
- Failure scenarios and mitigations
- Performance estimates
- Security considerations
- Monitoring and observability

**Example Template**: `tdds/template.md`

### 3. Capacity Planning Documents
- Traffic estimation
- Storage calculations
- Cost analysis
- Scaling thresholds
- Resource optimization

### 4. Trade-off Analyses
Deep dives comparing options:
- SQL vs NoSQL for specific use case
- Monorepo vs Polyrepo
- REST vs GraphQL vs gRPC
- Serverless vs Kubernetes
- Build vs Buy decisions

## Interview Preparation

Staff engineer interviews focus on:

### System Design Interviews
Practice designing these systems:
- [ ] URL shortener
- [ ] Pastebin
- [ ] Twitter
- [ ] Instagram
- [ ] YouTube
- [ ] Uber
- [ ] WhatsApp
- [ ] Typeahead/autocomplete
- [ ] Rate limiter
- [ ] Distributed cache
- [ ] News feed
- [ ] Web crawler
- [ ] Notification system
- [ ] API gateway

### Architecture Review Scenarios
- Reviewing proposed architectures
- Identifying bottlenecks
- Suggesting improvements
- Evaluating trade-offs

### Technical Leadership Scenarios
- Breaking down large projects
- Mentoring junior engineers
- Driving technical standards
- Managing technical debt

## Key Skills to Demonstrate

### 1. **Scalability**
- Horizontal vs vertical scaling
- Database sharding strategies
- CDN usage
- Caching layers
- Load balancing
- Auto-scaling

### 2. **Reliability**
- Fault tolerance patterns
- Circuit breakers
- Bulkheads
- Retry strategies
- Graceful degradation
- Disaster recovery

### 3. **Performance**
- Latency vs throughput
- Database indexing
- Query optimization
- Async processing
- Batch operations

### 4. **Security**
- Authentication vs Authorization
- OAuth 2.0 / OpenID Connect
- API security
- Data encryption
- DDoS protection
- Secret management

### 5. **Observability**
- Metrics (RED/USE methods)
- Distributed tracing
- Structured logging
- Alerting strategies
- SLIs/SLOs/SLAs

## Real-World Projects

Build these to demonstrate staff-level skills:

### Project 1: Multi-Region URL Shortener
- Global read replicas
- Geo-routing
- Conflict resolution
- Analytics pipeline
- Rate limiting
- Custom domains

**Demonstrates**: Distributed systems, scalability, data replication

### Project 2: Real-Time Collaboration Platform
- WebSocket infrastructure
- Operational Transform or CRDT
- Presence system
- Conflict resolution
- Persistence layer

**Demonstrates**: Real-time systems, consensus, state management

### Project 3: API Gateway with Service Mesh
- Request routing
- Authentication/authorization
- Rate limiting per tenant
- Circuit breaker
- Metrics aggregation
- A/B testing support

**Demonstrates**: Microservices, resilience, multi-tenancy

## Resources

### Books (Staff+ Level)
- [ ] **Designing Data-Intensive Applications** - Martin Kleppmann (MUST READ)
- [ ] **System Design Interview Vol 1 & 2** - Alex Xu
- [ ] **Building Microservices** - Sam Newman
- [ ] **Site Reliability Engineering** - Google
- [ ] **The Staff Engineer's Path** - Tanya Reilly
- [ ] **Software Architecture: The Hard Parts** - Neal Ford

### Online Resources
- [ ] System Design Primer (GitHub)
- [ ] ByteByteGo (YouTube)
- [ ] InfoQ Architecture Talks
- [ ] AWS Architecture Center
- [ ] Martin Fowler's blog
- [ ] High Scalability blog

### Company Engineering Blogs
- Netflix Tech Blog
- Uber Engineering
- LinkedIn Engineering
- Airbnb Engineering
- Slack Engineering
- Stripe Engineering
- Meta Engineering

## How This Connects to Your Current Work

### With Kubernetes
- Design scalable K8s architectures
- Multi-cluster strategies
- Service mesh implementations
- GitOps patterns
- Cost optimization

### With Kafka
- Event-driven architecture designs
- Stream processing patterns
- Data pipeline architectures
- Real-time analytics systems

### With React
- Micro-frontends architecture
- State management at scale
- Performance optimization
- Progressive enhancement

## Staff Engineer Artifacts to Create

1. **Portfolio of Design Documents**
   - 5-10 detailed system designs
   - Include diagrams (C4 model)
   - Show evolution over time

2. **ADR Repository**
   - 20+ decision records
   - Covering various domains
   - Show trade-off thinking

3. **Technical Blog Posts**
   - Deep dives on architecture decisions
   - Post-mortems and lessons learned
   - Scalability stories

4. **Open Source Contributions**
   - Infrastructure tools
   - Libraries for common patterns
   - Documentation improvements

5. **Speaking/Teaching**
   - Internal tech talks
   - Conference proposals
   - Mentoring materials

## Getting Started

1. **Week 1**: Read "Designing Data-Intensive Applications" Chapters 1-3
2. **Week 2**: Design URL shortener (basic → advanced)
3. **Week 3**: Write your first ADR for a real decision
4. **Week 4**: Pick a system design exercise and document thoroughly
5. **Ongoing**: Maintain this as your architecture portfolio

## Success Metrics

You're ready for staff engineer when you can:
- [ ] Design systems handling 100M+ users
- [ ] Articulate trade-offs clearly
- [ ] Estimate capacity needs accurately
- [ ] Identify failure modes proactively
- [ ] Propose multiple valid solutions
- [ ] Lead architecture reviews
- [ ] Mentor others on design
- [ ] Write compelling ADRs
- [ ] Communicate with non-technical stakeholders

## Next Steps

Start with: `exercises/01-url-shortener/README.md`
