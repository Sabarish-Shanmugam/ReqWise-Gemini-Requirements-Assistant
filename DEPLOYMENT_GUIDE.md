# 🚀 Quick Deployment Guide

## Step 1: Access Google AI Studio
1. Go to [https://aistudio.google.com/](https://aistudio.google.com/)
2. Sign in with your Google account
3. Click **"Gems"** in the left sidebar
4. Click **"Create new Gem"**

## Step 2: Configure Your Gem

### Basic Settings
- **Name:** ReqWise
- **Description:** Senior Requirements Engineer & DDD Specialist - Generates and evaluates BDD, DDD, User Stories, BRD, SRD, and HLR artifacts

### System Instructions
1. Open the file: **`GEM_INSTRUCTIONS.md`** from this repository
2. Copy the **entire contents**
3. Paste into the **"Instructions"** field in Gemini

## Step 3: Upload Knowledge Files

Click **"Add knowledge files"** and upload:

✅ **MASTER_STYLE_GUIDE** (your document with all 6 format templates)
- This file contains templates for: BDD, DDD, User Story, BRD, SRD, HLR
- **You've already uploaded this to your Gemini knowledge files**

✅ **ARCHITECTURE_POLICIES.md** (comprehensive policy document - INCLUDED)
- Located in: `knowledge_files/ARCHITECTURE_POLICIES.md`
- 9 major policy sections covering communication, security, performance, reliability, compliance
- Enables CONFLICT ALERT feature to detect policy violations
- **Upload this file to enable automatic conflict detection**

✅ **EXAMPLE_UL_TERMS.csv** (50 requirements engineering domain terms - INCLUDED)
- Located in: `knowledge_files/EXAMPLE_UL_TERMS.csv`
- Covers: DDD, BDD, architecture patterns, security, DevOps, compliance
- Extend with your organization-specific terminology

## Step 4: Test Your Gem

Try these sample commands:

### Generation Test
```
Generate a User Story with ACs for: User login with email and password
```

### Evaluation Test
```
EVALUATE: "The system should quickly process payments and notify users."
```

### Conversion Test
```
Convert this User Story to BDD format:
As a Customer, I want to reset my password via email, so that I can regain access to my account.
```

## Step 5: Verify Output Quality

Check that ReqWise:
- ✅ Defines 3-5 Ubiquitous Language terms at the start
- ✅ Declares the Bounded Context explicitly
- ✅ Uses imperative style ("The system SHALL...")
- ✅ Assigns stable IDs (FR-1.1, NFR-SEC-02, etc.)
- ✅ Includes measurable metrics (no vague terms like "fast" or "secure")
- ✅ Ends with: "UL adherence confirmed. BC boundaries declared. Template conformity checked."

## Expected Behavior

### When You Request Generation
ReqWise will ask: *"Which format would you like: BDD, DDD, User Story with ACs, BRD, SRD, or HLR?"*

### When You Request Evaluation
ReqWise will output:
```
## 🔍 Requirement Evaluation and Analysis

**Identified Format:** [format type]

**➡️ Gap Analysis:**
- Missing structural elements: [list]
- Ambiguity issues: [list]
- UL violations: [list]
- Atomicity violations: [list]
- CONFLICT ALERT: [if applicable]

**✅ Suggestions for Improvement:**
- [actionable fixes]

"Would you like me to convert this requirement into another format for review?"
```

## Troubleshooting

**Issue:** ReqWise doesn't follow the MASTER_STYLE_GUIDE templates
- **Fix:** Ensure the file is uploaded to knowledge files and visible in the Gem settings

**Issue:** UL terms are inconsistent
- **Fix:** Update `EXAMPLE_UL_TERMS.csv` with your domain-specific terms

**Issue:** No CONFLICT ALERT appears
- **Fix:** Upload `ARCHITECTURE_POLICIES.pdf` with explicit policies (e.g., "All inter-service communication MUST be asynchronous")

## Customization Tips

### Add Your Domain Terms
Edit `knowledge_files/EXAMPLE_UL_TERMS.csv`:
```csv
Term,Definition,Context,Example Usage
YourEntity,Your definition,Your context,Your example
```

### Define Architectural Policies
Create `ARCHITECTURE_POLICIES.pdf` with sections like:
- Communication Patterns (sync vs async)
- Security Requirements
- Performance Standards
- Technology Stack Constraints

### Override Templates
Your uploaded MASTER_STYLE_GUIDE **automatically overrides** default templates per the File Override Rule.

## Next Steps

1. ✅ Deploy the Gem using this guide
2. ✅ Test with real requirements from your backlog
3. ✅ Customize `EXAMPLE_UL_TERMS.csv` for your domain
4. ✅ Create `ARCHITECTURE_POLICIES.pdf` for conflict detection
5. ✅ Share the Gem with your team
6. ✅ Star this repository on GitHub!

---

**Need Help?** Open an issue in this repository or check the [demos](../demos/) folder for examples.
