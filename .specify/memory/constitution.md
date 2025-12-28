<!--
=============================================================================
SYNC IMPACT REPORT
=============================================================================
Version change: N/A → 1.0.0 (Initial constitution)

Modified principles: N/A (New constitution)

Added sections:
  - Core Principles (6 principles)
  - Key Standards (Content Guidelines, Technical Standards, Reusable Intelligence)
  - Personalization and Accessibility Framework
  - Constraints
  - Success Criteria
  - Governance

Removed sections: N/A

Templates status:
  ✅ plan-template.md - Compatible (Constitution Check section aligns with principles)
  ✅ spec-template.md - Compatible (User stories, requirements, success criteria structure aligned)
  ✅ tasks-template.md - Compatible (Phase-based structure supports incremental delivery)

Follow-up TODOs: None
=============================================================================
-->

# Panaversity AI-Native Textbook Framework Constitution

## Project Overview

**Description:** A standardized, spec-driven framework for creating interactive, AI-enhanced educational textbooks. This constitution governs all Panaversity textbooks built with Docusaurus, deployed to GitHub Pages, and enhanced with AI agents for personalized, accessible learning.

**Purpose:** To establish a scalable, reusable blueprint for AI-native textbooks that empower educators and learners worldwide. Each textbook becomes a living educational portal where specifications guide creation, AI agents facilitate interaction, and readers co-learn through adaptive, intelligent systems—democratizing access to cutting-edge knowledge across disciplines.

**Scope:**
- Framework for any technical subject (e.g., AI, robotics, engineering, sciences) with modular content structures
- Core requirements: Docusaurus-based sites, GitHub Pages deployment, integrated RAG chatbot for content interaction
- Extensible features: User authentication, personalization, multilingual support, and reusable AI agents
- Individual books inherit this constitution and define their specific topics, chapter outlines, and subject matter via dedicated specs

**Long-Term Vision:** To build a comprehensive library of AI-native textbooks supporting learners from foundational education (O/A Levels) to professional mastery. This ecosystem will evolve into an intelligent learning platform where AI agents adapt content in real-time, fostering global collaboration, ethical innovation, and inclusive education—positioning Panaversity as the leading open-source authority in AI-driven pedagogy.

**Target Audience:**
- Students at all levels (secondary, undergraduate, graduate) across technical disciplines
- Professionals, engineers, and researchers seeking practical, up-to-date skills
- Educators, institutions, and content creators building AI-enhanced curricula
- Global learners, including non-English speakers, through adaptive localization

## Core Principles

### I. AI-Native Learning

Design content for seamless human-AI collaboration. AI tools (chatbots, agents) MUST serve as active learning companions, not static references.

**Requirements:**
- Every chapter MUST support AI-assisted interaction via RAG chatbot
- Content MUST be structured for machine-readable querying (clear sections, semantic markup)
- AI agents MUST provide contextual, personalized responses based on user queries
- Interactive elements (code editors, quizzes) MUST integrate with AI assistance

### II. Spec-Driven Development

Every aspect—from content outlines to features—MUST originate from clear, executable specifications using Spec-Kit Plus, ensuring reproducibility and scalability.

**Requirements:**
- All features MUST have corresponding spec.md before implementation begins
- Specifications MUST include testable acceptance criteria
- Changes to core functionality MUST be traceable to spec amendments
- Individual textbooks MUST define their topics and outlines via dedicated specs inheriting this constitution

### III. Clarity Over Complexity

Favor intuitive explanations, visual aids, interactive examples, and progressive learning paths over unnecessary technical density.

**Requirements:**
- Content MUST be accessible to the defined target audience without requiring prior expertise beyond stated prerequisites
- Complex topics MUST include visual diagrams, step-by-step breakdowns, or interactive demonstrations
- Learning progression MUST follow a clear path from foundational concepts to advanced applications
- Technical jargon MUST be defined on first use and included in a glossary

### IV. Incremental and Deployable Progress

Adopt iterative development with frequent, functional deployments. Each milestone MUST deliver immediate value.

**Requirements:**
- Every merged feature MUST result in a deployable state
- Content MUST be published incrementally (chapters, sections) rather than waiting for complete books
- User feedback MUST be incorporated into subsequent iterations
- CI/CD pipelines MUST validate builds before deployment to GitHub Pages

### V. Ethics, Safety, and Responsible Innovation

Integrate discussions of alignment, bias mitigation, societal impact, and ethical deployment throughout all content.

**Requirements:**
- Every chapter MUST include an ethical reflection section addressing implications of the topic
- Examples and case studies MUST demonstrate responsible application
- Content MUST NOT promote harm, bias, discrimination, or unsafe practices
- AI agent responses MUST be reviewed for alignment with ethical guidelines

### VI. Open and Inclusive Access

Prioritize free, open-source tools, accessibility standards, and multilingual support to remove barriers to education.

**Requirements:**
- All tools and services MUST use free tiers or be open-source
- Content MUST comply with WCAG 2.1 AA accessibility standards
- Design MUST be mobile-first and responsive
- Multilingual support MUST be built into the framework architecture, including RTL languages (e.g., Urdu)

## Key Standards

### Content Guidelines

All textbooks inheriting this constitution MUST adhere to the following content standards:

**Chapter Structure:**
- Learning objectives (measurable outcomes)
- Core concepts with citations (APA style)
- Practical examples and code (language-appropriate)
- Exercises and quizzes with answer keys
- Ethical reflections and real-world implications

**Format Requirements:**
- Markdown with Docusaurus plugins for interactivity
- Embedded code editors for hands-on practice
- Diagrams (Mermaid, SVG) for visual explanations
- Quizzes with immediate feedback

**Quality Standards:**
- Minimum 70% original content
- External sources cited in APA style
- Zero plagiarism tolerance (0%)
- Semantic structure for accessibility

### Technical Standards

**Site Generation:**
- Docusaurus for documentation, theming, and static builds
- Consistent theming across all Panaversity textbooks
- Plugin ecosystem for interactivity

**Hosting and Deployment:**
- GitHub Pages with automated CI/CD via GitHub Actions
- Public GitHub repositories with semantic commits
- Branching strategies aligned with spec traceability

**AI Integration Stack:**
- RAG chatbot using OpenAI Agents SDK or ChatKit SDKs
- FastAPI backend for API layer
- Neon Serverless Postgres for data storage
- Qdrant Cloud (free tier) for vector search
- Chatbot MUST query full content or user-selected text

**Development Tools:**
- Spec-Kit Plus for specifications
- Claude Code (with subagents and Agent Skills) for content generation and automation
- Version control with semantic commits

### Reusable Intelligence

Leverage Claude Code subagents and modular Agent Skills for cross-book automation:
- Content templating and generation
- Translation pipelines with technical fidelity
- Personalization logic
- Quality assurance and validation

## Personalization and Accessibility Framework

### User Onboarding

- Optional signup/signin via Better-Auth.com
- Collect background data (experience level, preferred language, learning goals)
- Use collected data to inform content adaptations

### Dynamic Content Adaptation

- Per-chapter toggles for personalization (depth adjustment based on user profile)
- Localization toggles (language translation)
- Authenticated users receive personalized experiences
- Guest users receive default content with full functionality

### Multilingual Support

- Framework supports right-to-left languages (e.g., Urdu) via toggle buttons
- Translations MUST maintain technical fidelity through AI-assisted review
- Core content available in primary language before translation begins

## Constraints

**Toolset Limitations:**
- Limited to: Spec-Kit Plus, Claude Code, Docusaurus, GitHub Pages, OpenAI/ChatKit SDKs, FastAPI, Neon Serverless Postgres, Qdrant Cloud (free tier), Better-Auth
- All deployments MUST remain cost-free using free tiers

**Format Standards:**
- Text: Markdown
- Visuals: SVG/PNG
- Configuration: JSON/YAML
- No proprietary formats

**Resource Limits:**
- No paid services beyond free tiers
- Scalable within free tier constraints
- Performance optimized for free hosting

**Ethical Guardrails:**
- Prohibit content promoting harm, bias, or unsafe practices
- All examples MUST demonstrate responsible application
- AI responses MUST be reviewed for safety

## Success Criteria

### Core Validation

- [ ] Deployed Docusaurus site on GitHub Pages
- [ ] Functional RAG chatbot integrated with content
- [ ] 100% spec compliance for all features
- [ ] Verified deliverables (build success + AI integration)

### Quality Metrics

- [ ] Zero critical bugs in production
- [ ] WCAG 2.1 AA accessibility compliance
- [ ] Accurate, contextual AI responses
- [ ] Alignment with all ethical principles

### Extensibility

- [ ] Framework successfully inherited by at least one book project
- [ ] Measurable improvements in development cycles
- [ ] Documented patterns for new textbook creation

### Impact Measures

- [ ] Positive user engagement (GitHub stars, feedback, contributions)
- [ ] Plagiarism-free content (verified)
- [ ] Contributions to Panaversity's open ecosystem
- [ ] Growing community of learners and contributors

## Governance

### Constitution Authority

This constitution is binding for all derived projects. All textbooks built under the Panaversity AI-Native Textbook Framework MUST comply with these principles and standards.

### Amendment Process

1. Amendments MUST be proposed via spec proposals
2. Community review period of minimum 7 days
3. Consensus required for approval
4. All amendments MUST include migration plan for affected projects
5. Version number updated according to semantic versioning

### Compliance Review

- All PRs MUST verify compliance with constitution principles
- Architectural decisions MUST be documented via ADRs
- Regular audits for accessibility and ethical compliance

### Versioning Policy

- MAJOR: Backward incompatible governance/principle changes
- MINOR: New principles, sections, or materially expanded guidance
- PATCH: Clarifications, wording improvements, non-semantic refinements

**Version**: 1.0.0 | **Ratified**: 2025-12-27 | **Last Amended**: 2025-12-27
