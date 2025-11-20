# The 3-Step Validation Flow

This document demonstrates how ReqWise prioritizes validation checks when analyzing requirements.

## Validation Priority System

ReqWise uses a three-tier priority system to ensure the most critical issues are caught first:

1. **Priority 1:** Policy Conflict Detection
2. **Priority 2:** Vague Term Detection  
3. **Priority 3:** Format Compliance

---

## Example 1: Policy Conflict Takes Precedence

### Input Requirement
```
FR-6.1: The Payment API shall wait for a synchronous response from the external payment gateway and quickly return the result to the user.
```

### ReqWise Analysis

| Priority | Check | Result | Details |
|----------|-------|--------|---------|
| **P1** | Policy Conflict | ❌ **FAIL** | Violates "Asynchronous Communication Policy" - synchronous waiting is prohibited |
| **P2** | Vague Terms | ❌ **FAIL** | "Quickly" is non-measurable |
| **P3** | Format Compliance | ✅ Pass | Follows FR-XXX numbering convention |

### Output

```markdown
## Analysis Results for FR-6.1

### ❌ Violations Found

**Violation 1: Policy Conflict (PRIORITY 1)**
- **Rule Violated:** Asynchronous Communication Policy (ARCHITECTURE_POLICIES § 2.1)
- **Problematic Text:** "shall wait for a synchronous response"
- **Issue:** All inter-service communication must be event-driven and asynchronous

**Violation 2: Vague Term (PRIORITY 2)**
- **Rule Violated:** Unambiguity Rule (MASTER_STYLE_GUIDE § 3.2)
- **Problematic Text:** "quickly"
- **Issue:** Non-measurable performance criterion

### ✅ Proposed Correction

**Original:**
> FR-6.1: The Payment API shall wait for a synchronous response from the external payment gateway and quickly return the result to the user.

**Corrected:**
> FR-6.1: The Payment Service shall publish a PaymentRequested event to the message queue within 50ms. The Payment Gateway Adapter subscribes to this event, processes the payment, and publishes a PaymentProcessed or PaymentFailed event. The Order Service subscribes to payment events and updates the Order status accordingly.

**Changes Made:**
- Replaced synchronous waiting with event-driven architecture
- Replaced "quickly" with specific metric: "within 50ms"
- Used Ubiquitous Language: Payment Service, Order Service, PaymentRequested event
- Separated concerns: Payment Service, Gateway Adapter, Order Service
```

---

## Example 2: Vague Terms Without Policy Conflicts

### Input Requirement
```
US-42: As a Customer, I want the dashboard to load fast so that I have a good user experience.
```

### ReqWise Analysis

| Priority | Check | Result | Details |
|----------|-------|--------|---------|
| **P1** | Policy Conflict | ✅ Pass | No architectural policy violations |
| **P2** | Vague Terms | ❌ **FAIL** | "Fast" and "good user experience" are non-measurable |
| **P3** | Format Compliance | ⚠️ Warning | Missing Gherkin acceptance criteria |

### Output

```markdown
## Analysis Results for US-42

### ❌ Violations Found

**Violation 1: Vague Terms (PRIORITY 2)**
- **Rule Violated:** Unambiguity Rule (MASTER_STYLE_GUIDE § 3.2)
- **Problematic Text:** "load fast" and "good user experience"
- **Issue:** Subjective and non-measurable criteria

**Violation 2: Missing Acceptance Criteria (PRIORITY 3)**
- **Rule Violated:** User Story Template (MASTER_STYLE_GUIDE § 4.1)
- **Issue:** No Gherkin Given/When/Then scenarios provided

### ✅ Proposed Correction

**Original:**
> US-42: As a Customer, I want the dashboard to load fast so that I have a good user experience.

**Corrected:**

## User Story: Customer Dashboard Performance

**ID:** US-42

**As a** registered Customer  
**I want** the dashboard to load within 1.5 seconds  
**So that** I can quickly access my account information without frustration

### Acceptance Criteria

#### Scenario 1: Dashboard Initial Load
**Given** a Customer is authenticated and navigates to /dashboard  
**When** the page loads  
**Then** the First Contentful Paint (FCP) occurs within 800ms  
**And** the page is fully interactive (TTI) within 1.5 seconds  
**And** all critical widgets (Account Balance, Recent Transactions) are visible

#### Scenario 2: Dashboard Load on Slow Connection
**Given** a Customer on a 3G connection (1.6 Mbps)  
**When** the dashboard loads  
**Then** the page becomes interactive within 3 seconds  
**And** a loading skeleton is displayed during data fetch

### Non-Functional Requirements
- **Performance:** FCP < 800ms, TTI < 1.5s on 4G connection
- **Accessibility:** WCAG 2.1 AA compliant

**Changes Made:**
- Replaced "fast" with specific metrics: FCP < 800ms, TTI < 1.5s
- Replaced "good user experience" with measurable outcomes
- Added Gherkin acceptance criteria with edge cases
- Included slow connection scenario for realistic testing
```

---

## Example 3: Format Issues Only

### Input Requirement
```
The system needs authentication.
```

### ReqWise Analysis

| Priority | Check | Result | Details |
|----------|-------|--------|---------|
| **P1** | Policy Conflict | ✅ Pass | No architectural policy violations |
| **P2** | Vague Terms | ⚠️ Warning | "Needs" is weak, but context is too minimal to assess |
| **P3** | Format Compliance | ❌ **FAIL** | Does not follow any template structure |

### Output

```markdown
## Analysis Results

### ❌ Violations Found

**Violation 1: Insufficient Detail (PRIORITY 3)**
- **Rule Violated:** Minimum Requirement Standard (MASTER_STYLE_GUIDE § 2.1)
- **Issue:** Requirement lacks context, acceptance criteria, and measurable outcomes

### ✅ Proposed Correction

**Original:**
> The system needs authentication.

**Corrected (User Story Format):**

## User Story: Customer Authentication

**ID:** US-101

**As a** registered Customer  
**I want** to authenticate using my email and password  
**So that** I can securely access my account

### Acceptance Criteria

#### Scenario 1: Successful Login
**Given** a Customer with email "user@example.com" exists  
**When** the Customer submits valid credentials  
**Then** the system generates a JWT token valid for 24 hours  
**And** redirects to the Dashboard within 500ms

#### Scenario 2: Invalid Credentials
**Given** a Customer enters incorrect credentials  
**When** the Customer submits the login form  
**Then** the system displays "Invalid email or password"  
**And** does not reveal which field is incorrect

### Non-Functional Requirements
- **Security:** Passwords hashed with bcrypt (cost factor 12)
- **Performance:** Login response < 500ms (p95)

**Alternative (High-Level Requirement Format):**

**HLR-AUTH-001:** The system shall provide secure authentication for Customers using email and password credentials, with password hashing (bcrypt, cost factor 12) and JWT token generation (24-hour expiration).

**Changes Made:**
- Expanded minimal statement into complete User Story
- Added specific authentication method (email/password)
- Included security requirements (bcrypt hashing)
- Added measurable performance criteria
- Provided alternative HLR format
```

---

## Summary Table

| Scenario | P1 (Policy) | P2 (Vague) | P3 (Format) | Primary Issue |
|----------|-------------|------------|-------------|---------------|
| Example 1 | ❌ Fail | ❌ Fail | ✅ Pass | Policy Conflict |
| Example 2 | ✅ Pass | ❌ Fail | ⚠️ Warning | Vague Terms |
| Example 3 | ✅ Pass | ⚠️ Warning | ❌ Fail | Format Issues |

## Key Takeaways

1. **Policy conflicts are always flagged first** - They represent architectural violations that could cause system-wide issues
2. **Vague terms are caught second** - They lead to misinterpretation and rework
3. **Format compliance is checked last** - Important for consistency, but less critical than semantic correctness
4. **All violations are reported** - ReqWise doesn't stop at the first issue; it provides comprehensive feedback
