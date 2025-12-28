---
id: 002
title: Chapter 1 Implementation Plan
stage: plan
date: 2025-12-27
surface: agent
model: claude-sonnet-4-5-20250929
feature: 002-chapter-1-intro
branch: 002-chapter-1-intro
user: Hina Zargham
command: /sp.plan
labels: ["plan", "chapter-1", "content-generation", "research", "diagrams", "mermaid"]
links:
  spec: specs/002-chapter-1-intro/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/002-chapter-1-intro/plan.md
tests:
  - N/A (planning document)
---

## Prompt

/sp.plan Chapter 1: Introduction to Physical AI and Embodied Intelligence – Content Generation

**Create:** Docusaurus Markdown file with frontmatter, learning objectives, 6 main sections, 3 Mermaid diagrams, exercises, ethical reflection, APA references.

**Section structure:** (1) Hook and Physical AI definition, (2) Embodied intelligence theory + history, (3) Digital vs. Embodied comparison, (4) Humanoid advantage (4 benefits), (5) Textbook roadmap (4 modules + capstone), (6) Ethics and safety.

**Research approach:** Research-concurrent (gather sources while drafting). Target 6-8 citations (4+ peer-reviewed post-2020, 2 foundational classics like Brooks 1991, Pfeifer & Bongard 2006). Use Google Scholar, arXiv, high-impact journals (Science Robotics, IEEE RAS, RSS, ICRA). APA citation style.

**Quality validation:** Word count 1,600-2,200, Flesch-Kincaid grade 10-12, 3 Mermaid.js diagrams (comparison, timeline, architecture), 4 open-ended exercises, ethical reflection (4 themes + thought question), no vendor mentions, no code, engaging tone.

**Decisions documented:**
1. Diagram format: Mermaid.js only (reproducibility, version control) vs. Mermaid + CC images
2. Historical depth: Brief mention + timeline diagram vs. detailed timeline section
3. Module preview: Single combined paragraph vs. separate per-module paragraphs
4. Citation strategy: Research-concurrent vs. upfront research

**Testing strategy:** Acceptance criteria validation, local Docusaurus build, mermaid.live preview, self-review for flow/motivation, GitHub Pages deployment verification.

**Technical details:** Organize by phases: (1) Research – concurrent source gathering, (2) Foundation – objectives/hook/roadmap, (3) Analysis – citations/diagrams, (4) Synthesis – exercises/ethics/polish. Tools: Claude Code subagents, mermaid.live, free-tier only. Output: Single Markdown file `/docs/chapter-01.md`.

## Response snapshot

Created comprehensive implementation plan for Chapter 1 content generation with:

**Technical Context:**
- Content type: Educational prose (Markdown), not software
- Dependencies: Docusaurus (rendering), Mermaid.js (diagrams)
- Performance goals: 1,600-2,200 words, Flesch-Kincaid 10-12, 2-3 diagrams, 6-8 citations
- Constraints: No code, no vendors, conceptual hardware only, zero plagiarism, free-tier tools

**Constitution Check:** ✅ ALL 6 PRINCIPLES PASSED
- I. AI-Native Learning: Semantic markup for RAG queries
- II. Spec-Driven: Dedicated spec.md with testable criteria
- III. Clarity: Grade 10-12, visual aids, progressive disclosure
- IV. Incremental: Independently deployable chapter
- V. Ethics: Dedicated 200-400 word section, integrated throughout
- VI. Open Access: Free tools, accessible Markdown, translation-ready

**Phase 0: Research & Outline** (5 research tasks):
1. Foundational literature (Brooks 1991, Pfeifer & Bongard 2006)
2. Recent research (4+ peer-reviewed post-2020)
3. Humanoid milestones (5-7 entries for timeline)
4. Ethical case studies (1-2 examples)
5. Diagram design (Mermaid.js types: comparison, timeline, architecture)

**Design Decisions** (4 documented):
- Diagram format: Mermaid.js only (reproducibility, no licensing issues)
- Historical depth: Brief + timeline diagram (maintains word count, conceptual focus)
- Module preview: Single paragraph (builds excitement without spoiling details)
- Citation strategy: Research-concurrent (efficient, source selection based on writing needs)

**Phase 1: Content Structure** (3 deliverables):
1. **content-outline.md**: 10-section structure (frontmatter, objectives, 6 main sections, exercises, references), 1,650-2,200 word budget
2. **diagrams/**: 3 Mermaid source files (digital-vs-embodied.mmd, humanoid-timeline.mmd, system-architecture.mmd) with captions
3. **quickstart.md**: 4-phase workflow (Foundation 2-3h, Analysis 3-4h, Synthesis 3-4h, Validation 1-2h), total 9-13 hours

**Tools & Workflow:**
- Writing: Claude Code subagents with spec.md/research.md context
- Citations: Manual APA formatting or Zotero
- Readability: Hemingway Editor or readable.com
- Diagrams: mermaid.live preview
- Testing: Docusaurus build, plagiarism checker

## Outcome

- ✅ Impact: Complete implementation plan ready for execution, all Phase 0/1 deliverables specified
- 🧪 Tests: Constitution check (6/6 pass), plan structure validation
- 📁 Files: `specs/002-chapter-1-intro/plan.md`
- 🔁 Next prompts: Execute Phase 0 (research.md), Phase 1 (content-outline.md, diagrams/, quickstart.md), then write chapter
- 🧠 Reflection: Successfully adapted software plan template to content generation context; constitution check validated all principles; clear 4-phase workflow with time estimates

## Evaluation notes (flywheel)

- Failure modes observed: None—plan generation completed successfully
- Graders run and results (PASS/FAIL): Manual validation PASS (plan completeness, phase structure, constitution alignment)
- Prompt variant (if applicable): Standard /sp.plan workflow adapted for content generation (not software development)
- Next experiment (smallest change to try): Execute Phase 0/1, validate time estimates against actual content creation duration
