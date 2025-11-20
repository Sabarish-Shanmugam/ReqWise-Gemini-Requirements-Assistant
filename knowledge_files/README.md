# ReqWise Knowledge Files

This directory contains the reference documents that define ReqWise's validation rules and domain knowledge.

## Required Files

### 1. MASTER_STYLE_GUIDE.docx
**Purpose:** Corporate requirements style guide and templates

**Should Include:**
- User Story template with mandatory sections
- High-Level Requirement (HLR) format
- Software Requirements Document (SRD) structure
- Gherkin acceptance criteria examples
- Unambiguity rules (forbidden vague terms)
- Measurability standards
- Testability criteria

**Example Content:**
```
§ 3.2 Unambiguity Rule
Forbidden terms: quickly, efficiently, user-friendly, robust, scalable, 
fast, slow, large, small, many, few, soon, later, better, worse

Required: Specific metrics with units (ms, MB, %, count, etc.)
```

### 2. EXAMPLE_UL_TERMS.csv ✅
**Purpose:** Ubiquitous Language definitions for your domain

**Format:** `Term,Definition,Context,Example Usage`

**Included:** 50 requirements engineering and software architecture domain terms covering:
- Requirements Engineering (FR, NFR, User Story, Acceptance Criteria, Traceability)
- Domain-Driven Design (Aggregate Root, Entity, Value Object, Bounded Context)
- Architecture Patterns (Microservices, CQRS, Event Sourcing, Saga, Circuit Breaker)
- Security & Compliance (OAuth 2.0, JWT, RBAC, PII, GDPR, Encryption)
- DevOps & Reliability (SLI, SLO, Error Budget, Canary Deployment, Feature Flags)

**Customization:** Extend with your organization's specific domain terms

### 3. ARCHITECTURE_POLICIES.md ✅
**Purpose:** Architectural constraints and policies for CONFLICT ALERT feature

**Included:** Comprehensive policy document with 9 major sections:

#### § 1. Communication Patterns
- Asynchronous communication policy (event-driven, no sync calls)
- API response time standards (p50/p95/p99 thresholds)

#### § 2. Data Governance
- Personal data handling (PII encryption, retention, access control)
- Data consistency models (strong vs. eventual consistency)

#### § 3. Security Requirements
- Authentication & authorization (OAuth 2.0, JWT, MFA, bcrypt)
- Input validation & sanitization (SQL injection, XSS prevention)

#### § 4. Performance & Scalability
- Horizontal scalability requirements (stateless design)
- Database query performance (50ms indexed, 200ms joins)

#### § 5. Reliability & Fault Tolerance
- Circuit breaker pattern (50% failure threshold, 30s open)
- Retry & backoff strategy (exponential backoff with jitter)

#### § 6. Observability & Monitoring
- Logging requirements (error, audit, performance)
- Metrics & alerting (latency, throughput, error rate, saturation)

#### § 7. Testing Requirements
- Test coverage standards (≥80% unit, integration, E2E)
- Non-functional testing (load, stress, security, chaos)

#### § 8. Deployment & Operations
- Zero-downtime deployment (blue-green, canary)
- Database migration backward compatibility

#### § 9. Compliance & Audit
- Regulatory compliance (GDPR, HIPAA, PCI-DSS, SOC 2)
- Audit trail requirements

**CONFLICT ALERT Examples:**
```
🚨 POLICY VIOLATION: § 1.1 Asynchronous Communication Policy
Input: "The Order Service SHALL make a synchronous HTTP call to Inventory Service"
Issue: Synchronous inter-service communication is prohibited
Fix: Use event-driven async pattern with domain events
```

## File Status

- ✅ `EXAMPLE_UL_TERMS.csv` - **50 requirements engineering domain terms included**
- ✅ `ARCHITECTURE_POLICIES.md` - **Comprehensive policies for CONFLICT ALERT feature**
- ⚠️ `MASTER_STYLE_GUIDE.docx` - **You must provide this** (templates for BDD, DDD, User Story, BRD, SRD, HLR)

## How to Customize

1. **Replace MASTER_STYLE_GUIDE.docx** with your organization's template
2. **Extend EXAMPLE_UL_TERMS.csv** with additional domain-specific terminology
3. **Customize ARCHITECTURE_POLICIES.md** with your team's specific constraints
4. Upload all three files when configuring your ReqWise Gem

## Deployment Notes

When uploading to Gemini:
- **ARCHITECTURE_POLICIES.md** can be uploaded as-is (Gemini accepts Markdown)
- Alternatively, convert to PDF if preferred: `ARCHITECTURE_POLICIES.pdf`
- The policies will enable ReqWise to detect conflicts and violations automatically

## Policy Enforcement

ReqWise will check requirements against all policies in ARCHITECTURE_POLICIES and flag violations with:
- 🚨 CONFLICT ALERT header
- Specific policy section violated (e.g., § 1.1)
- Explanation of the issue
- Suggested compliant fix

This ensures all requirements align with your architectural standards before development begins.
