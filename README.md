# 🚀 ReqWise: Turning vague ideas into precise, testable requirements 🚀

## Overview

**ReqWise** is a Custom AI Assistant (Gem) built on Gemini to enforce Domain-Driven Design (DDD), Behavior-Driven Development (BDD), and Measurability in software requirements.

### The Problem

Software teams waste countless hours on:
- **Vague requirements** that lead to misinterpretation
- **Rework cycles** caused by ambiguous acceptance criteria
- **Architectural conflicts** discovered too late in development
- **Non-testable specifications** that can't be validated

### The Solution

ReqWise acts as your requirements quality assurance assistant, preventing costly rework by:
- ✅ Enforcing corporate standards and style guides
- ✅ Detecting policy conflicts before development begins
- ✅ Converting between requirement formats (User Stories ↔ BDD ↔ SRD)
- ✅ Ensuring all requirements use Ubiquitous Language (UL)
- ✅ Validating measurability and testability

## Core Features

ReqWise operates in three intelligent modes:

### 1. 🔍 **EVALUATION/ANALYST MODE**
Analyze existing requirements against your corporate standards.

**Triggers:** `EVALUATE`, `ANALYZE`, `REVIEW`

**Capabilities:**
- Detect policy conflicts (e.g., synchronous vs. asynchronous communication rules)
- Flag vague or ambiguous terms
- Cite specific rule violations from your style guide
- Propose corrected, compliant statements

### 2. ✍️ **GENERATION/CREATOR MODE**
Generate requirements artifacts from scratch using your templates.

**Triggers:** `GENERATE`, `WRITE`, `CREATE`

**Capabilities:**
- Produce User Stories with proper Gherkin acceptance criteria
- Create High-Level Requirements (HLR) documents
- Generate Software Requirements Documents (SRD)
- Enforce Ubiquitous Language terminology
- Include all mandatory sections per your style guide

### 3. 🔄 **CONVERSION MODE**
Transform requirements between different formats while maintaining quality.

**Triggers:** `CONVERT`, `TRANSFORM`

**Capabilities:**
- Convert User Stories to BDD Gherkin scenarios
- Transform informal descriptions into formal SRD format
- Simultaneously validate compliance during conversion
- Preserve semantic meaning across formats

## Deployment Guide

Follow these steps to create your own ReqWise Gem:

### Step 1: Create a New Gem
1. Navigate to [Google AI Studio](https://aistudio.google.com/)
2. Click on **"Create new Gem"** or access Gems from the left sidebar
3. Name your Gem: **"ReqWise"**

### Step 2: Configure the System Prompt
1. Copy the entire contents of [`GEM_INSTRUCTIONS.md`](./GEM_INSTRUCTIONS.md)
2. Paste it into the **"Instructions"** field in your Gem configuration

### Step 3: Upload Knowledge Files
Upload the following files from the `knowledge_files/` directory:

- **`MASTER_STYLE_GUIDE.docx`** - Your corporate requirements style guide
- **`EXAMPLE_UL_TERMS.csv`** - Ubiquitous Language definitions for your domain
- **`ARCHITECTURE_POLICIES.pdf`** - Architectural policies and constraints

### Step 4: Test Your Gem
Try these sample commands:

```
EVALUATE: "The system should quickly process user requests."
```

```
GENERATE: A User Story for user authentication with email and password
```

```
CONVERT: This User Story to BDD Gherkin format
```

## Repository Structure

```
ReqWise-Gemini-Requirements-Assistant/
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── feature_request.md      # Template for suggesting new rules
├── GEM_INSTRUCTIONS.md             # The main System Prompt
├── knowledge_files/                # Reference documents
│   ├── MASTER_STYLE_GUIDE.docx    # Corporate style guide
│   ├── EXAMPLE_UL_TERMS.csv       # Ubiquitous Language terms
│   └── ARCHITECTURE_POLICIES.pdf  # Architectural policies
├── demos/
│   └── VALIDATION_FLOW.md         # 3-Step validation process
└── README.md                       # This file
```

## Customization

### Adding Your Own Style Guide

Replace `knowledge_files/MASTER_STYLE_GUIDE.docx` with your organization's requirements template. Ensure it includes:

- **Artifact Templates:** User Story, HLR, SRD formats
- **Mandatory Sections:** What must be included in each artifact type
- **Ubiquitous Language:** Domain-specific terminology
- **Quality Rules:** Unambiguity, measurability, testability criteria

### Defining Architectural Policies

Update `knowledge_files/ARCHITECTURE_POLICIES.pdf` with your team's constraints:

- Communication patterns (sync vs. async)
- Technology stack restrictions
- Security requirements
- Performance standards

### Extending Ubiquitous Language

Edit `knowledge_files/EXAMPLE_UL_TERMS.csv` to include your domain terms:

```csv
Term,Definition,Context
Customer,A registered user with an active subscription,E-commerce domain
Order,A collection of line items with payment information,E-commerce domain
```

## How It Works: The 3-Step Validation Flow

ReqWise uses a priority-based validation system. See [`demos/VALIDATION_FLOW.md`](./demos/VALIDATION_FLOW.md) for detailed examples.

**Priority 1:** Policy Conflict Detection  
**Priority 2:** Vague Term Detection  
**Priority 3:** Format Compliance

## Contributing

We welcome contributions! To suggest new validation rules or improvements:

1. Use the [Feature Request Template](.github/ISSUE_TEMPLATE/feature_request.md)
2. Describe the rule and provide examples
3. Explain the business value

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For questions or issues:
- 📧 Open an issue in this repository
- 💬 Discuss in the Discussions tab
- 📖 Review the [demos](./demos/) for examples

---

**Built with ❤️ using Google Gemini Custom Gems**
