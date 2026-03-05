# Learning Roadmap: System Design for Staff & Principal Engineers

## Your Learning Journey

This roadmap guides you through mastering **System Design** - the #1 skill for Staff+ engineers. You'll learn to design scalable, reliable systems like the ones you use every day.

## What is System Design?

**System Design** is the art and science of architecting large-scale distributed systems that are:
- **Scalable**: Handle millions of users
- **Reliable**: 99.99% uptime
- **Maintainable**: Easy to extend and debug
- **Cost-Effective**: Optimized for resources

### Why System Design?
- 🎯 **Required for Staff+**: Every promotion requires design skills
- 💼 **Interview Essential**: All FAANG interviews include system design
- 🏗️ **Real-World Impact**: Design decisions affect millions of users
- 📈 **Career Accelerator**: Distinguishes senior from staff engineers

### What You'll Design
- Social media platforms (Twitter, Instagram)
- E-commerce systems (Amazon, Shopify)
- Streaming services (Netflix, YouTube)
- Messaging platforms (WhatsApp, Slack)
- Real-time systems (Uber, DoorDash)

## Prerequisites (Week 0)

### Knowledge
- [ ] Networking basics (HTTP, TCP, DNS)
- [ ] Database fundamentals (SQL, NoSQL)
- [ ] **Some** experience with distributed systems
- [ ] Completed Kafka Phase 1-2 (understand messaging)
- [ ] Basic understanding of caching, load balancing

### Tools
- [ ] Draw.io or Lucidchart (for diagrams)
- [ ] Paper and pen (fastest for thinking!)
- [ ] Calculator (back-of-envelope calculations)

**Time**: 1-2 hours
**Cost**: $0

## Phase 1: Fundamentals (Week 1-2)

### Goal
Master the building blocks used in every system design.

### Exercises
1. **Exercise 01: Numbers Every Engineer Should Know** ⭐ START HERE
   - Latency numbers (disk, RAM, network)
   - Throughput calculations
   - Storage math (PB, EB)
   - Cost estimations
   - **Time**: 2-3 hours
   - **Key Takeaway**: L1 cache: 0.5ns, Disk seek: 10ms, Network: 100ms

2. **Exercise 02: Load Balancing**
   - Round-robin, least connections, consistent hashing
   - L4 vs L7 load balancing
   - Health checks and failover
   - Design: Load balancer for 10K requests/sec
   - **Time**: 3-4 hours
   - **Integration**: Use with your AWS ALB knowledge!

3. **Exercise 03: Caching Strategies**
   - Cache-aside, write-through, write-back
   - Cache eviction (LRU, LFU, FIFO)
   - CDN (CloudFront, Cloudflare)
   - Design: Multi-tier caching system
   - **Time**: 3-4 hours
   - **Integration**: Redis/ElastiCache from your paths

4. **Exercise 04: Database Scaling**
   - Replication (master-slave, master-master)
   - Partitioning/Sharding (horizontal scaling)
   - Indexes and query optimization
   - SQL vs NoSQL trade-offs
   - Design: Scale database to 1B records
   - **Time**: 4-5 hours
   - **Integration**: PostgreSQL, ClickHouse knowledge helps!

5. **Exercise 05: CDN (Content Delivery Network)**
   - Edge locations and caching
   - Cache invalidation strategies
   - Static vs dynamic content
   - Design: Serve images to 100M users globally
   - **Time**: 2-3 hours
   - **Integration**: CloudFront (AWS), S3

6. **Exercise 06: Message Queues** ⭐ YOU'LL EXCEL HERE
   - Queue vs pub/sub (SQS vs SNS vs Kafka)
   - At-most-once, at-least-once, exactly-once
   - Dead letter queues
   - Design: Asynchronous task processing system
   - **Time**: 3-4 hours
   - **Integration**: Your Kafka knowledge is gold here!

### Checkpoint
- [ ] Can explain CAP theorem and trade-offs
- [ ] Understand horizontal vs vertical scaling
- [ ] Know when to use caching vs database
- [ ] Can calculate throughput and latency
- [ ] Comfortable with distributed system concepts

**Total Time**: 18-24 hours

## Phase 2: Core System Design Patterns (Week 3-4)

### Goal
Learn reusable patterns used in real systems.

### Exercises
7. **Exercise 07: API Design**
   - REST vs GraphQL vs gRPC
   - Versioning strategies
   - Rate limiting and throttling
   - API gateway patterns
   - Design: Public API for 100K developers
   - **Time**: 4-5 hours

8. **Exercise 08: Data Replication**
   - Single-leader, multi-leader, leaderless
   - Conflict resolution (LWW, vector clocks)
   - Consistency models (strong, eventual, causal)
   - Design: Multi-datacenter replication
   - **Time**: 4-5 hours

9. **Exercise 09: Consistent Hashing**
   - Hash ring concept
   - Adding/removing nodes
   - Virtual nodes
   - Design: Distributed cache (like Memcached)
   - **Time**: 3-4 hours
   - **Integration**: DynamoDB uses this!

10. **Exercise 10: Rate Limiting**
    - Token bucket, leaky bucket, fixed window
    - Sliding window log
    - Distributed rate limiting
    - Design: Rate limiter for API (1000 req/min per user)
    - **Time**: 3-4 hours

11. **Exercise 11: Heartbeat & Health Checks**
    - Failure detection
    - Quorum and leader election
    - Split-brain problem
    - Design: Service discovery system
    - **Time**: 3-4 hours
    - **Integration**: Kubernetes liveness/readiness probes!

### Checkpoint
- [ ] Can apply design patterns to problems
- [ ] Understand trade-offs in replication
- [ ] Know how to implement rate limiting
- [ ] Can design resilient systems

**Total Time**: 18-24 hours

## Phase 3: Classic Interview Questions (Week 5-6)

### Goal
Design systems asked in real interviews.

### Exercises
12. **Exercise 12: Design URL Shortener (like bit.ly)** ⭐ CLASSIC
    - Hash generation (MD5, Base62)
    - Database schema
    - Caching strategy
    - Analytics and redirects
    - Scale: 100M URLs, 1000 requests/sec
    - **Time**: 4-5 hours

13. **Exercise 13: Design Pastebin**
    - Text storage (S3, database)
    - Expiration policies
    - Syntax highlighting
    - Scale: 10M pastes/day
    - **Time**: 3-4 hours

14. **Exercise 14: Design Twitter** ⭐ IMPORTANT
    - Timeline generation (fan-out on write vs read)
    - Tweet storage and indexing
    - Follow/follower relationships
    - Trending topics
    - Scale: 300M users, 500M tweets/day
    - **Time**: 6-8 hours
    - **Integration**: Kafka for event streaming!

15. **Exercise 15: Design Instagram**
    - Photo upload and storage (S3)
    - Feed generation
    - Newsfeed ranking
    - Image CDN
    - Scale: 500M users, 100M photos/day
    - **Time**: 6-8 hours

16. **Exercise 16: Design Uber** ⭐ CHALLENGING
    - Geospatial indexing (QuadTree, Google S2)
    - Real-time location updates
    - Matching algorithm (riders to drivers)
    - Surge pricing
    - Scale: 10M rides/day
    - **Time**: 8-10 hours
    - **Integration**: Kafka for location streams, Redis for caching

17. **Exercise 17: Design Web Crawler**
    - URL frontier (priority queue)
    - Politeness policy
    - Duplicate detection (Bloom filter)
    - Distributed crawling
    - Scale: 1B pages/day
    - **Time**: 5-6 hours

### Checkpoint
- [ ] Can design Twitter-scale systems
- [ ] Understand fan-out strategies
- [ ] Can handle geospatial data
- [ ] Know how to store and serve images at scale
- [ ] Comfortable with interview format

**Total Time**: 32-40 hours

## Phase 4: Data-Intensive Systems (Week 7-8)

### Goal
Design systems that process massive amounts of data.

### Exercises
18. **Exercise 18: Design YouTube** ⭐ COMPLEX
    - Video upload and processing (transcoding)
    - CDN for video delivery
    - Recommendation system
    - View counter (eventual consistency)
    - Scale: 500 hours uploaded/min, 1B hours watched/day
    - **Time**: 8-10 hours

19. **Exercise 19: Design Netflix**
    - Video encoding and ABR (Adaptive Bitrate)
    - Content recommendation (ML pipeline)
    - Global CDN (Open Connect)
    - A/B testing infrastructure
    - Scale: 200M subscribers, 1B hours/week
    - **Time**: 8-10 hours

20. **Exercise 20: Design Search Engine (Google)** ⭐ VERY CHALLENGING
    - Web crawler
    - Indexer (inverted index)
    - Query processor and ranking
    - Distributed storage
    - Scale: 100B pages, 100K queries/sec
    - **Time**: 10-12 hours
    - **Integration**: Elasticsearch knowledge helps!

21. **Exercise 21: Design Analytics Platform (Google Analytics)**
    - Event collection (high write throughput)
    - Time-series data storage
    - Real-time vs batch processing
    - Dashboards and reporting
    - Scale: 100M events/sec
    - **Time**: 6-8 hours
    - **Integration**: ClickHouse is PERFECT for this!

22. **Exercise 22: Design Log Aggregation (ELK, Splunk)**
    - Log collection (agents, syslog)
    - Parsing and indexing
    - Search and alerting
    - Retention policies
    - Scale: 1 TB/day
    - **Time**: 6-8 hours
    - **Integration**: Kafka for streaming, Elasticsearch for search

### Checkpoint
- [ ] Can design video streaming platforms
- [ ] Understand large-scale data processing
- [ ] Know ML system infrastructure
- [ ] Can design search and analytics systems

**Total Time**: 38-48 hours

## Phase 5: Real-Time & Distributed Systems (Week 9-10)

### Goal
Design highly available, low-latency systems.

### Exercises
23. **Exercise 23: Design Chat System (WhatsApp, Slack)** ⭐ IMPORTANT
    - WebSocket for real-time communication
    - Message storage and sync
    - Group chat and channels
    - Read receipts and online status
    - End-to-end encryption
    - Scale: 1B users, 100B messages/day
    - **Time**: 8-10 hours

24. **Exercise 24: Design Notification System**
    - Push notifications (iOS, Android, Web)
    - Email, SMS, in-app notifications
    - Priority and rate limiting
    - Template management
    - Scale: 10M notifications/hour
    - **Time**: 5-6 hours
    - **Integration**: SNS, SQS, Kafka

25. **Exercise 25: Design Stock Exchange**
    - Order matching engine
    - Market data distribution
    - Low-latency requirements (<1ms)
    - ACID transactions
    - Audit and compliance
    - Scale: 1M orders/sec
    - **Time**: 8-10 hours
    - **Integration**: In-memory data grids, Kafka

26. **Exercise 26: Design Distributed Lock (Chubby, ZooKeeper)**
    - Leader election (Raft, Paxos)
    - Consensus algorithms
    - Failure detection
    - Use cases (configuration management)
    - **Time**: 6-8 hours
    - **Integration**: etcd in Kubernetes!

27. **Exercise 27: Design Rate Limiter (Distributed)**
    - Token bucket across multiple nodes
    - Redis-based implementation
    - Synchronized clocks (NTP)
    - Handling clock skew
    - **Time**: 5-6 hours

### Checkpoint
- [ ] Can design real-time communication systems
- [ ] Understand consensus algorithms basics
- [ ] Know how to build low-latency systems
- [ ] Can design distributed coordination services

**Total Time**: 32-40 hours

## Phase 6: E-Commerce & Transactions (Week 11)

### Goal
Design systems with strong consistency requirements.

### Exercises
28. **Exercise 28: Design Payment System (Stripe)** ⭐ CRITICAL
    - ACID transactions
    - Idempotency keys
    - Reconciliation and auditing
    - PCI compliance
    - Fraud detection
    - Scale: 1M transactions/hour
    - **Time**: 8-10 hours

29. **Exercise 29: Design E-Commerce Platform (Amazon)**
    - Product catalog
    - Inventory management
    - Shopping cart
    - Order processing pipeline
    - Recommendation engine
    - Scale: 10M products, 1M orders/day
    - **Time**: 8-10 hours

30. **Exercise 30: Design Ticket Booking System**
    - Seat selection (locking mechanism)
    - Concurrency control
    - Payment integration
    - Cancellation and refunds
    - Scale: 100K bookings/hour
    - **Time**: 6-8 hours

31. **Exercise 31: Design Food Delivery (DoorDash)**
    - Restaurant management
    - Real-time driver tracking
    - Routing and dispatching
    - Dynamic pricing
    - Scale: 1M deliveries/day
    - **Time**: 6-8 hours
    - **Integration**: Like Uber but with 3-way matching!

### Checkpoint
- [ ] Can design transactional systems
- [ ] Understand payment system requirements
- [ ] Know how to handle inventory and locking
- [ ] Can design marketplace platforms

**Total Time**: 28-36 hours

## Phase 7: Infrastructure & Tools (Week 12)

### Goal
Design developer infrastructure and platforms.

### Exercises
32. **Exercise 32: Design Distributed Cache (Redis Cluster)**
    - Sharding strategies
    - Replication and failover
    - Persistence options
    - Memory management
    - **Time**: 5-6 hours

33. **Exercise 33: Design Message Queue (Kafka, RabbitMQ)** ⭐ YOU KNOW THIS!
    - Partitioning and replication
    - Consumer groups
    - Retention policies
    - Exactly-once semantics
    - **Time**: 6-8 hours
    - **Integration**: Apply your Kafka knowledge!

34. **Exercise 34: Design API Gateway**
    - Request routing
    - Authentication and authorization
    - Rate limiting and caching
    - Service discovery
    - **Time**: 5-6 hours
    - **Integration**: AWS API Gateway

35. **Exercise 35: Design CI/CD Pipeline**
    - Build orchestration
    - Artifact storage
    - Deployment strategies (blue/green, canary)
    - Rollback mechanisms
    - **Time**: 5-6 hours
    - **Integration**: Connects to CI/CD learning path!

36. **Exercise 36: Design Monitoring System (Prometheus)**
    - Metrics collection (push vs pull)
    - Time-series database
    - Alerting rules
    - Dashboard visualization
    - **Time**: 5-6 hours
    - **Integration**: Your Prometheus path!

### Checkpoint
- [ ] Can design infrastructure components
- [ ] Understand platform engineering
- [ ] Know developer tool requirements
- [ ] Can design observability systems

**Total Time**: 26-32 hours

## Phase 8: Advanced Topics (Week 13-14)

### Goal
Master advanced concepts for complex systems.

### Exercises
37. **Exercise 37: Design Multi-Tenant SaaS Platform**
    - Tenant isolation (shared vs dedicated)
    - Resource quotas
    - Data partitioning
    - Billing and metering
    - **Time**: 6-8 hours

38. **Exercise 38: Design Content Moderation System**
    - ML model serving
    - Human review workflow
    - Appeals process
    - Real-time vs batch
    - **Time**: 5-6 hours

39. **Exercise 39: Design A/B Testing Platform**
    - Experiment configuration
    - Traffic splitting
    - Statistical significance
    - Results dashboard
    - **Time**: 5-6 hours

40. **Exercise 40: Design Distributed Tracing (Jaeger, Zipkin)**
    - Span collection
    - Trace aggregation
    - Sampling strategies
    - Performance impact
    - **Time**: 5-6 hours
    - **Integration**: AWS X-Ray, OpenTelemetry!

41. **Exercise 41: Design Feature Flag System**
    - Flag evaluation (real-time)
    - Targeting and rollout rules
    - SDK design
    - Analytics integration
    - **Time**: 4-5 hours

42. **Exercise 42: Design Time-Series Database (InfluxDB, Prometheus)**
    - Compression techniques
    - Downsampling and retention
    - Query optimization
    - Horizontal scaling
    - **Time**: 6-8 hours

### Checkpoint
- [ ] Can design SaaS platforms
- [ ] Understand ML system infrastructure
- [ ] Know experimentation platforms
- [ ] Can design observability tools

**Total Time**: 31-39 hours

## Phase 9: Complete Capstone Project (Week 15-18)

### Goal
Design and document a complete, production-grade system.

### Capstone: Design "CloudHub" - Multi-Cloud DevOps Platform

**Overview**: A platform like HashiCorp Cloud or Datadog that manages infrastructure across AWS, GCP, Azure.

**Requirements**:
- Support 100K organizations
- Manage 10M cloud resources
- 99.99% uptime SLA
- Real-time alerts
- Multi-region deployment
- Enterprise security

**Deliverables**:

1. **Architecture Document** (15-20 pages)
   - High-level architecture diagram
   - Component deep-dives
   - API design
   - Database schema
   - Infrastructure as Code
   - **Time**: 20-25 hours

2. **Capacity Planning**
   - Traffic estimates
   - Storage calculations
   - Cost projections
   - Scaling strategies
   - **Time**: 8-10 hours

3. **Failure Scenarios**
   - FMEA (Failure Mode and Effects Analysis)
   - Disaster recovery plan
   - Incident response
   - Chaos engineering
   - **Time**: 10-12 hours

4. **Security & Compliance**
   - Threat modeling
   - Data encryption
   - Audit logging
   - Compliance certifications (SOC 2, HIPAA)
   - **Time**: 8-10 hours

5. **Operations Runbook**
   - Deployment procedures
   - Monitoring and alerting
   - Debugging playbooks
   - On-call procedures
   - **Time**: 8-10 hours

6. **Presentation**
   - 30-minute presentation
   - Q&A preparation
   - Trade-off discussions
   - **Time**: 6-8 hours

### Checkpoint
- [ ] Complete architecture document
- [ ] Passed peer review (ask colleagues/friends)
- [ ] Can defend design decisions
- [ ] Documented trade-offs and alternatives
- [ ] Ready for real Staff+ interviews!

**Total Time**: 60-75 hours

## Total Learning Time

| Phase | Hours | Weeks | Key Skill |
|-------|-------|-------|-----------|
| Prerequisites | 1-2 | 0.5 | Setup |
| Phase 1: Fundamentals | 18-24 | 2 | Building blocks |
| Phase 2: Patterns | 18-24 | 2 | Reusable patterns |
| Phase 3: Classic Interviews | 32-40 | 2 | Twitter, Uber, Instagram |
| Phase 4: Data-Intensive | 38-48 | 2 | YouTube, Search, Analytics |
| Phase 5: Real-Time | 32-40 | 2 | Chat, Notifications, Stock Exchange |
| Phase 6: E-Commerce | 28-36 | 1 | Payments, Transactions |
| Phase 7: Infrastructure | 26-32 | 1 | Cache, Queue, API Gateway |
| Phase 8: Advanced | 31-39 | 2 | Multi-tenant, ML, Tracing |
| Phase 9: Capstone | 60-75 | 3-4 | Complete system |
| **Total** | **284-360** | **17-20** | **Staff+ Ready** |

## Integration with Other Paths

### Kafka
- Message queue designs (Phase 1)
- Event streaming architectures (Phase 4)
- Design Kafka itself (Phase 7)

### ClickHouse
- Analytics platforms (Phase 4)
- Time-series databases (Phase 8)
- OLAP vs OLTP trade-offs

### AWS
- Use AWS services in designs
- Understand managed vs self-hosted
- Cost calculations

### Kubernetes
- Container orchestration decisions
- Service mesh architectures
- Multi-cloud deployments

## System Design Interview Framework

Use this for every design:

### 1. Requirements (5-10 minutes)
**Functional**: What features?
- Who are the users?
- What actions can they perform?

**Non-Functional**: What constraints?
- Scale (users, requests, data)
- Performance (latency, throughput)
- Availability (uptime SLA)
- Consistency requirements

### 2. Capacity Estimation (5 minutes)
```
Users: 100M daily active
Write: 10M tweets/day = 115 writes/sec
Read: 1B timeline views/day = 11.5K reads/sec
Storage: 10M * 140 bytes * 365 days * 3 years = XX TB
```

### 3. API Design (5 minutes)
```
POST /api/v1/tweets
GET /api/v1/timeline/:user_id
POST /api/v1/follow
```

### 4. Database Schema (5 minutes)
```sql
users (id, username, email, created_at)
tweets (id, user_id, content, created_at)
follows (follower_id, followee_id)
```

### 5. High-Level Design (10-15 minutes)
Draw boxes and arrows:
- Clients (web, mobile)
- Load balancer
- Application servers
- Caches
- Databases
- Message queues

### 6. Deep Dive (15-20 minutes)
Pick 2-3 components:
- Timeline generation algorithm
- Scaling the database
- Caching strategy

### 7. Identify Bottlenecks (5 minutes)
- Single point of failure?
- Hotspots?
- Rate limiting?

### Total: 45-60 minutes (typical interview)

## Common Mistakes to Avoid

### ❌ Don't
1. Jump to solution without clarifying requirements
2. Over-engineer the solution
3. Ignore constraints (pretend infinite resources)
4. Design in silence (think out loud!)
5. Forget to estimate capacity
6. Ignore non-functional requirements
7. Design without trade-offs discussion

### ✅ Do
1. Ask clarifying questions
2. Start simple, then scale
3. Do back-of-envelope calculations
4. Communicate your thinking
5. Discuss trade-offs explicitly
6. Consider failure scenarios
7. Draw diagrams (visual communication)

## Success Metrics

You'll know you've mastered system design when:

✅ Can design any system in 45 minutes  
✅ Naturally think about trade-offs  
✅ Ask the right clarifying questions  
✅ Can estimate capacity accurately  
✅ Know when to use which technology  
✅ Can explain complex systems simply  
✅ Pass Staff+ engineer interviews  
✅ Contribute to architecture discussions at work  

## Learning Strategies

### 1. Draw Everything
- Architecture diagrams
- Sequence diagrams
- ER diagrams
- Use draw.io or paper

### 2. Think in Numbers
- Always estimate scale
- Calculate throughput
- Storage requirements
- Cost projections

### 3. Study Real Systems
- Read engineering blogs (Netflix, Uber, Airbnb)
- AWS re:Invent talks
- Open source project architectures
- System design whitepapers

### 4. Practice with Peers
- Mock interviews
- Design reviews
- Critique each other's designs
- Time-boxed practice (45 min)

### 5. Build Side Projects
- Implement designs at small scale
- Validate assumptions
- Learn from failures

## Resources

### Books ⭐ ESSENTIAL
- **"Designing Data-Intensive Applications"** by Martin Kleppmann (MUST READ!)
- **"System Design Interview"** by Alex Xu (Vol 1 & 2)
- **"Web Scalability for Startup Engineers"** by Artur Ejsmont
- **"Building Microservices"** by Sam Newman

### Courses
- **Grokking the System Design Interview** (educative.io) - Classic
- **System Design Primer** (GitHub) - Free!
- **Scalability Lecture** by David Malan (Harvard CS75)

### Blogs
- **High Scalability** (highscalability.com)
- **Engineering blogs**: Netflix,Uber, Airbnb, Pinterest, Twitter
- **AWS Architecture Blog**

### Videos
- **System Design Interview YouTube channels**
- **AWS re:Invent talks**
- **InfoQ presentations**

### Practice Platforms
- **Pramp** (free mock interviews)
- **interviewing.io** (paid)
- **LeetCode** (system design section)

### Communities
- **System Design Reddit** (r/systemdesign)
- **Discord servers** for interview prep
- **LinkedIn groups**

## Engineering Blogs to Follow

Must-reads:
- **Netflix Tech Blog** - Chaos engineering, microservices
- **Uber Engineering** - Real-time systems, geospatial
- **Airbnb Engineering** - Data infrastructure
- **Pinterest Engineering** - Scaling visual discovery
- **Twitter Engineering** - Serving billions of tweets
- **Slack Engineering** - Real-time messaging
- **Cloudflare Blog** - CDN and security
- **AWS Architecture Blog** - Cloud patterns

## You've Got This! 🏗️

System design seems intimidating, but it's just combining building blocks you already know!

**Your advantages**:
- ✅ You understand Kafka (messaging, event streaming)
- ✅ You know databases (PostgreSQL, ClickHouse)
- ✅ You've deployed on Kubernetes (distributed systems!)
- ✅ You understand caching (Redis)

**You're already 40% there!** Just need to learn patterns and practice applying them.

**Start with Phase 1, design one system per week, and you'll be Staff Engineer ready in 4-5 months!** 🚀✨
