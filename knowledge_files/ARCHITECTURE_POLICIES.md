# ARCHITECTURE POLICIES
## Requirements Engineering & Software Development Standards

**Version:** 1.0  
**Last Updated:** 2025-11-21  
**Scope:** All software requirements artifacts (BDD, DDD, User Stories, BRD, SRD, HLR)

---

## § 1. COMMUNICATION PATTERNS

### § 1.1 Asynchronous Communication Policy

**Policy Statement:**  
All inter-service communication in microservices architectures MUST be event-driven and asynchronous using message queues or event buses.

**Prohibited:**
- Synchronous HTTP calls between internal services
- Direct database access across service boundaries
- Blocking wait operations for external service responses

**Permitted Exceptions:**
- External third-party API integrations (with circuit breaker pattern)
- Real-time user-facing operations with <100ms latency requirements (must be documented)

**Violation Example:**
```
❌ "The Order Service SHALL wait for a synchronous response from the Payment Service."
```

**Compliant Example:**
```
✅ "The Order Service SHALL publish an OrderCreated event. The Payment Service subscribes to this event and publishes a PaymentProcessed or PaymentFailed event upon completion."
```

**Rationale:** Prevents cascading failures, improves scalability, enables independent service deployment.

---

### § 1.2 API Response Time Standards

**Policy Statement:**  
All user-facing API endpoints MUST respond within the following thresholds:

| Endpoint Type | p50 | p95 | p99 |
|---------------|-----|-----|-----|
| Read Operations | 100ms | 200ms | 500ms |
| Write Operations | 200ms | 500ms | 1000ms |
| Search/Query | 300ms | 800ms | 2000ms |
| Batch Operations | 1000ms | 3000ms | 5000ms |

**Violation Example:**
```
❌ "The dashboard SHALL load quickly."
```

**Compliant Example:**
```
✅ "The dashboard SHALL achieve First Contentful Paint (FCP) within 800ms (p95) and Time to Interactive (TTI) within 1.5 seconds (p95)."
```

---

## § 2. DATA GOVERNANCE

### § 2.1 Personal Data Handling

**Policy Statement:**  
All requirements involving Personally Identifiable Information (PII) MUST specify:
1. Data classification level (Public, Internal, Confidential, Restricted)
2. Encryption requirements (at-rest and in-transit)
3. Retention period and deletion policy
4. Access control requirements (RBAC/ABAC)

**Violation Example:**
```
❌ "The system SHALL store customer email addresses."
```

**Compliant Example:**
```
✅ "The system SHALL store customer email addresses (PII - Confidential) encrypted at-rest using AES-256, with access restricted to Customer Service role via RBAC. Data SHALL be retained for 7 years post-account-closure and purged automatically thereafter."
```

---

### § 2.2 Data Consistency Model

**Policy Statement:**  
All requirements MUST explicitly state the consistency model:

- **Strong Consistency:** Financial transactions, inventory updates, authentication
- **Eventual Consistency:** Analytics, reporting, non-critical notifications
- **Causal Consistency:** Social feeds, comment threads

**Violation Example:**
```
❌ "The system SHALL update the product inventory."
```

**Compliant Example:**
```
✅ "The Inventory Service SHALL update product stock levels with strong consistency using distributed transactions (2PC) to prevent overselling."
```

---

## § 3. SECURITY REQUIREMENTS

### § 3.1 Authentication & Authorization

**Policy Statement:**  
All authentication requirements MUST specify:
1. Authentication method (OAuth 2.0, SAML, JWT, etc.)
2. Token expiration policy
3. Multi-factor authentication (MFA) requirements
4. Session management strategy

**Mandatory Standards:**
- Passwords MUST be hashed using bcrypt (cost factor ≥12) or Argon2
- JWT tokens MUST expire within 24 hours for user sessions
- Refresh tokens MUST expire within 30 days
- MFA MUST be enforced for administrative roles

**Violation Example:**
```
❌ "The system SHALL authenticate users securely."
```

**Compliant Example:**
```
✅ "The Authentication Service SHALL authenticate users via OAuth 2.0 with JWT tokens (24-hour expiration). Passwords SHALL be hashed using bcrypt (cost factor 12). Administrative roles SHALL require MFA via TOTP."
```

---

### § 3.2 Input Validation & Sanitization

**Policy Statement:**  
All user input MUST be validated and sanitized to prevent injection attacks.

**Mandatory Checks:**
- SQL Injection: Use parameterized queries or ORM
- XSS: Sanitize HTML input, use Content Security Policy (CSP)
- Command Injection: Whitelist allowed commands, avoid shell execution
- Path Traversal: Validate file paths against whitelist

**Violation Example:**
```
❌ "The system SHALL accept user file uploads."
```

**Compliant Example:**
```
✅ "The system SHALL accept user file uploads with the following validations: file type whitelist (PDF, DOCX, PNG, JPG), maximum size 10MB, virus scanning via ClamAV, and storage in isolated S3 bucket with pre-signed URLs."
```

---

## § 4. PERFORMANCE & SCALABILITY

### § 4.1 Horizontal Scalability Requirement

**Policy Statement:**  
All services MUST be designed for horizontal scalability (stateless, no session affinity).

**Prohibited:**
- In-memory session storage (use Redis/Memcached)
- Local file system storage (use object storage: S3, Azure Blob)
- Hardcoded server addresses (use service discovery: Consul, Eureka)

**Violation Example:**
```
❌ "The application SHALL store user sessions in memory."
```

**Compliant Example:**
```
✅ "The application SHALL store user sessions in Redis with 30-minute TTL, enabling stateless horizontal scaling across multiple instances."
```

---

### § 4.2 Database Query Performance

**Policy Statement:**  
All database queries MUST execute within 50ms (p95) for indexed lookups and 200ms (p95) for complex joins.

**Mandatory Practices:**
- All foreign keys MUST have indexes
- Queries returning >1000 rows MUST use pagination
- N+1 query problems MUST be resolved via eager loading or batch queries

**Violation Example:**
```
❌ "The system SHALL retrieve customer order history."
```

**Compliant Example:**
```
✅ "The system SHALL retrieve customer order history using an indexed query on customer_id, returning paginated results (50 orders per page) with query execution time <50ms (p95)."
```

---

## § 5. RELIABILITY & FAULT TOLERANCE

### § 5.1 Circuit Breaker Pattern

**Policy Statement:**  
All external service integrations MUST implement circuit breaker pattern with the following thresholds:

- **Failure Threshold:** 50% error rate over 10 requests
- **Open Duration:** 30 seconds
- **Half-Open Test Requests:** 3 requests

**Violation Example:**
```
❌ "The system SHALL call the external payment gateway API."
```

**Compliant Example:**
```
✅ "The system SHALL call the external payment gateway API with circuit breaker protection (50% failure threshold, 30s open duration). Upon circuit open, the system SHALL queue payment requests for retry."
```

---

### § 5.2 Retry & Backoff Strategy

**Policy Statement:**  
All transient failure scenarios MUST implement exponential backoff retry with jitter.

**Standard Configuration:**
- **Max Retries:** 3 attempts
- **Initial Delay:** 100ms
- **Backoff Multiplier:** 2x
- **Max Delay:** 5 seconds
- **Jitter:** ±25% randomization

**Violation Example:**
```
❌ "The system SHALL retry failed API calls."
```

**Compliant Example:**
```
✅ "The system SHALL retry failed API calls using exponential backoff (initial delay 100ms, 2x multiplier, max 3 retries, max delay 5s) with ±25% jitter to prevent thundering herd."
```

---

## § 6. OBSERVABILITY & MONITORING

### § 6.1 Logging Requirements

**Policy Statement:**  
All requirements MUST specify logging for:
1. **Error Logging:** All exceptions with stack traces
2. **Audit Logging:** All state-changing operations (who, what, when)
3. **Performance Logging:** All operations exceeding SLA thresholds

**Prohibited:**
- Logging PII in plain text (mask email, phone, SSN)
- Logging passwords or API keys

**Violation Example:**
```
❌ "The system SHALL log user login attempts."
```

**Compliant Example:**
```
✅ "The system SHALL log user login attempts with: timestamp, masked email (u***@example.com), IP address, success/failure status, and failure reason (invalid password, account locked). Logs SHALL be retained for 90 days in centralized logging (ELK/Splunk)."
```

---

### § 6.2 Metrics & Alerting

**Policy Statement:**  
All critical operations MUST emit metrics and define alert thresholds.

**Required Metrics:**
- **Latency:** p50, p95, p99 response times
- **Throughput:** Requests per second
- **Error Rate:** Percentage of failed requests
- **Saturation:** CPU, memory, disk usage

**Alert Thresholds:**
- Error rate >5% for 5 minutes → Page on-call engineer
- Latency p95 >2x SLA for 5 minutes → Page on-call engineer
- CPU >80% for 10 minutes → Warning notification

**Violation Example:**
```
❌ "The system SHALL monitor payment processing."
```

**Compliant Example:**
```
✅ "The system SHALL emit payment processing metrics (latency p95, error rate, throughput) to Prometheus. Alerts SHALL trigger if error rate >5% for 5 minutes or latency p95 >1000ms for 5 minutes."
```

---

## § 7. TESTING REQUIREMENTS

### § 7.1 Test Coverage Standards

**Policy Statement:**  
All requirements MUST be testable and specify acceptance tests.

**Minimum Coverage:**
- **Unit Tests:** ≥80% code coverage
- **Integration Tests:** All external service interactions
- **End-to-End Tests:** All critical user journeys

**Violation Example:**
```
❌ "The system SHALL process payments correctly."
```

**Compliant Example:**
```
✅ "The system SHALL process payments correctly, verified by:
- Unit tests: Payment validation logic (≥80% coverage)
- Integration tests: Payment gateway API mock responses (success, decline, timeout)
- E2E tests: Complete checkout flow from cart to confirmation email"
```

---

### § 7.2 Non-Functional Testing

**Policy Statement:**  
All performance, security, and reliability requirements MUST include test criteria.

**Required Tests:**
- **Load Testing:** Sustained load at 2x expected peak traffic
- **Stress Testing:** Identify breaking point (gradual load increase)
- **Security Testing:** OWASP Top 10 vulnerability scanning
- **Chaos Testing:** Random service failure injection (for critical paths)

**Violation Example:**
```
❌ "The system SHALL handle high traffic."
```

**Compliant Example:**
```
✅ "The system SHALL handle 10,000 concurrent users (2x expected peak), verified by load testing with JMeter. Performance SHALL degrade gracefully with <5% error rate and <2s latency at peak load."
```

---

## § 8. DEPLOYMENT & OPERATIONS

### § 8.1 Zero-Downtime Deployment

**Policy Statement:**  
All deployments MUST support zero-downtime using blue-green or canary strategies.

**Requirements:**
- Database migrations MUST be backward-compatible for 1 release cycle
- API changes MUST maintain backward compatibility (versioning)
- Feature flags MUST be used for gradual rollout

**Violation Example:**
```
❌ "The system SHALL be deployed to production."
```

**Compliant Example:**
```
✅ "The system SHALL be deployed using canary strategy (10% → 50% → 100% traffic shift over 2 hours). Database migrations SHALL be backward-compatible. Rollback SHALL be automated if error rate >2%."
```

---

## § 9. COMPLIANCE & AUDIT

### § 9.1 Regulatory Compliance

**Policy Statement:**  
All requirements handling regulated data MUST specify compliance framework.

**Applicable Regulations:**
- **GDPR:** EU personal data (right to erasure, data portability)
- **HIPAA:** Healthcare data (encryption, audit trails)
- **PCI-DSS:** Payment card data (tokenization, no storage of CVV)
- **SOC 2:** Customer data security controls

**Violation Example:**
```
❌ "The system SHALL store credit card information."
```

**Compliant Example:**
```
✅ "The system SHALL tokenize credit card information via Stripe API (PCI-DSS compliant). No raw card data SHALL be stored. Only last 4 digits and expiration date SHALL be retained for display purposes."
```

---

## CONFLICT DETECTION EXAMPLES

### Example 1: Synchronous Communication Violation
**Input Requirement:**
> "FR-3.2: The Order Service SHALL make a synchronous HTTP call to the Inventory Service to check stock availability."

**CONFLICT ALERT:**
```
🚨 POLICY VIOLATION: § 1.1 Asynchronous Communication Policy
This requirement mandates synchronous inter-service communication, which is prohibited.

Suggested Fix:
"FR-3.2: The Order Service SHALL publish an InventoryCheckRequested event. The Inventory Service subscribes to this event and publishes an InventoryAvailable or InventoryUnavailable event."
```

---

### Example 2: Performance SLA Violation
**Input Requirement:**
> "NFR-PERF-01: The search API SHALL respond within 5 seconds."

**CONFLICT ALERT:**
```
🚨 POLICY VIOLATION: § 1.2 API Response Time Standards
The specified 5-second response time exceeds the maximum allowed p99 threshold of 2 seconds for search/query operations.

Suggested Fix:
"NFR-PERF-01: The search API SHALL respond within 300ms (p50), 800ms (p95), and 2000ms (p99)."
```

---

### Example 3: Security Policy Violation
**Input Requirement:**
> "FR-AUTH-01: The system SHALL store user passwords using MD5 hashing."

**CONFLICT ALERT:**
```
🚨 POLICY VIOLATION: § 3.1 Authentication & Authorization
MD5 is cryptographically broken and prohibited for password hashing.

Suggested Fix:
"FR-AUTH-01: The system SHALL store user passwords hashed using bcrypt with cost factor 12."
```

---

## POLICY ENFORCEMENT CHECKLIST

When evaluating requirements, ReqWise SHALL check:

- [ ] § 1.1 - No synchronous inter-service calls
- [ ] § 1.2 - Response times within SLA thresholds
- [ ] § 2.1 - PII handling includes encryption, retention, access control
- [ ] § 2.2 - Consistency model explicitly stated
- [ ] § 3.1 - Authentication method and token expiration specified
- [ ] § 3.2 - Input validation and sanitization defined
- [ ] § 4.1 - Stateless design for horizontal scalability
- [ ] § 4.2 - Database query performance metrics specified
- [ ] § 5.1 - Circuit breaker for external services
- [ ] § 5.2 - Retry strategy with exponential backoff
- [ ] § 6.1 - Logging requirements (error, audit, performance)
- [ ] § 6.2 - Metrics and alert thresholds defined
- [ ] § 7.1 - Test coverage criteria specified
- [ ] § 7.2 - Non-functional testing criteria defined
- [ ] § 8.1 - Zero-downtime deployment strategy
- [ ] § 9.1 - Regulatory compliance framework cited

---

**Document Control:**  
This document SHALL be reviewed quarterly and updated as architectural standards evolve.

**Approval Authority:**  
Chief Architect, VP of Engineering

**Effective Date:**  
2025-11-21
