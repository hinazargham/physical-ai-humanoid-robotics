# Specification Clarifications and Amendments
**Date**: 2025-12-27
**Specification**: 001-physical-ai-robotics (Physical AI & Humanoid Robotics Textbook)
**Status**: Proposed Amendments

## Purpose

This document addresses ambiguities, missing assumptions, incomplete requirements, and scope conflicts identified in the book specification. These clarifications must be incorporated before proceeding to `/sp.plan`.

---

## Section 1: Ambiguous Terms - Definitions and Standards

### 1.1 Hardware/Software Requirements Detail Levels

**Replace FR-003 language "educational only, no pricing" with:**

```markdown
**FR-003**: System MUST provide front matter including preface, learning outcomes aligned with the 6 curriculum outcomes, and hardware/software requirements overview following these detail levels:

**Detail Level 1 (Required - Conceptual Categories):**
- Describe hardware categories and purposes (e.g., "GPU for simulation rendering," "LiDAR sensor for depth perception," "Embedded compute board for real-time control")
- Explain software ecosystem components (e.g., "ROS 2 for robot communication," "Gazebo for physics simulation")

**Detail Level 2 (Allowed - Specific Examples with Disclaimers):**
- Mention specific models as educational examples only (e.g., "NVIDIA Jetson Orin Nano (example embedded board)")
- Include disclaimer: "Specific products mentioned for educational reference only; not endorsements"
- Provide specifications relevant to learning (e.g., "16GB RAM recommended for Isaac Sim")

**Detail Level 3 (Prohibited - Commercial Information):**
- No prices, cost comparisons, or value assessments
- No vendor links, purchase recommendations, or "buy here" buttons
- No statements like "best," "cheapest," or "recommended for purchase"
```

**Add to Assumptions:**
```markdown
- Hardware overviews prioritize helping learners understand system requirements and component roles, not facilitating purchasing decisions.
- Specific hardware examples selected based on prevalence in educational/research settings and open documentation availability.
```

---

### 1.2 Practical Code Example Standards

**Add new requirements after FR-002:**

```markdown
**FR-002a - Code Example Standards**: Each chapter's code examples MUST follow these standards:

**Code Example Types:**
1. **Snippet** (5-20 lines): Illustrates single concept, may require additional context from surrounding text
2. **Standalone** (20-100 lines): Complete runnable example with minimal setup, executable in standard environment
3. **Exercise** (100-300 lines): Multi-file example for hands-on practice, may span multiple code blocks

**Quantity per Chapter:**
- Foundational chapters (Ch 1-2): 0-1 snippets (conceptual focus)
- Technical chapters (Ch 3-14): 2-4 examples (mix of snippets and standalone)
- Capstone chapter (Ch 15): 1 exercise (integrated project)

**Quality Standards:**
- All code MUST be syntactically valid and tested in target environment (versions specified in setup guides)
- Include inline comments for non-obvious logic (aim for 20-30% comment density)
- Provide setup prerequisites before code block (e.g., "Requires: ROS 2 Humble, Python 3.10+, rclpy package")
- Error handling optional for clarity—add comment "Simplified for education; production code requires error handling"
- Code MUST follow PEP 8 (Python), ROS 2 style guide (when applicable)

**Testing Standard:**
- Code examples tested in Docker containers with specified dependencies before publication
- "Runnable" means: executes without modification in documented environment, produces expected output or behavior
```

---

### 1.3 Simulation Exercise Execution Model

**Add new requirement after FR-002a:**

```markdown
**FR-002b - Simulation Exercise Format**: Simulation exercises MUST follow this instructional guide structure:

**Format Type**: Instructional guides for local execution (not browser-based or cloud-hosted)

**Structure Requirements:**
1. **Prerequisites Section** (before exercise):
   - Software versions (e.g., "Gazebo 11.10+, ROS 2 Humble")
   - Environment setup reference (e.g., "Complete Setup Guide A.2 before proceeding")
   - Estimated time to complete (e.g., "30-45 minutes")

2. **Step-by-Step Instructions**:
   - Commands to execute, with expected outputs
   - Configuration file changes with before/after comparisons
   - Launch sequences with parameter explanations

3. **Expected Outcomes**:
   - Screenshots or descriptions of correct simulation behavior
   - Key metrics to verify (e.g., "Robot reaches target position within 5% error")
   - Visual indicators of success (e.g., "Gazebo window shows robot standing upright")

4. **Troubleshooting Section**:
   - 3-5 common issues with solutions (e.g., "If simulation crashes: check GPU drivers, reduce physics timestep")
   - Links to relevant documentation or community resources

**Validation Standard:**
- Exercises tested by content creators in clean environments matching setup guides
- Users execute exercises locally; textbook provides guidance, not execution environment
```

**Add to Out of Scope (clarification):**
```markdown
- Browser-based simulation environments or cloud-hosted execution platforms (exercises run on user's local machine per setup guides)
```

---

### 1.4 Word Count Distribution

**Replace FR-005 and SC-008 with:**

```markdown
**FR-005 - Content Word Count Allocation**: Total content MUST meet these word count targets:

**Distribution:**
- **Front Matter**: 1,500-2,000 words
  - Preface: 500-700 words
  - Learning Outcomes: 300-400 words
  - Hardware/Software Overview: 700-900 words

- **Chapters 1-15**: 1,500-2,500 words each (core prose only)
  - **Target Range**: 22,500-37,500 words across all chapters
  - Flexibility: ±10% per chapter acceptable for content coherence (e.g., Chapter 15 capstone may reach 2,750 words)

- **Back Matter**: 1,000-1,500 words
  - Setup Guides: 500-800 words (summary; detailed guides in appendices)
  - Glossary: 300-500 words
  - Resource Links: 200 words

- **Total Content Range**: 25,000-41,000 words

**Word Count Exclusions** (not counted toward totals):
- Code blocks and code comments
- Exercise question text and answer keys
- Image captions and alt text (but must be present)
- Navigation elements and UI text
- Diagram labels and annotations

**Word Count Inclusions** (counted toward totals):
- All prose content (body paragraphs, list items)
- Section headings and subheadings
- Admonition content (:::note, :::tip, :::warning boxes)
- Table content (if prose-heavy tables are used)
```

**Update SC-008:**
```markdown
**SC-008**: Textbook contains minimum 25,000 words of educational prose content (measured by automated word count tool, excluding code blocks, exercises, captions, and navigation) with distribution aligned to FR-005 allocation.
```

---

### 1.5 Exercise Structure and Answer Keys

**Add new requirement after FR-002b:**

```markdown
**FR-002c - Exercise Structure and Answer Keys**: Each chapter MUST include exercises following this structure:

**Exercise Types and Quantities per Chapter:**

1. **Conceptual Questions** (3-5 per chapter):
   - Format: Numbered short-answer questions
   - Purpose: Test theory comprehension and ability to explain concepts
   - Example: "Explain why humanoid robots require more complex balance control than wheeled robots. (3-4 sentences)"

2. **Code Challenges** (1-2 per technical chapter, 0 for conceptual chapters):
   - Format: Modify/extend provided code examples
   - Purpose: Apply programming concepts hands-on
   - Example: "Modify the publisher node to send messages at 5 Hz instead of 1 Hz. Test your changes."

3. **Ethics Reflection** (1 per chapter):
   - Format: Open-ended discussion prompt
   - Purpose: Critical thinking about societal implications
   - Example: "Consider a humanoid robot deployed in elderly care. What privacy concerns arise from always-on cameras? How might these be mitigated?"

**Answer Key Format:**

- **Conceptual Questions**:
  - Model answers with key points (2-4 sentences)
  - Acceptable alternative phrasings noted
  - Common misconceptions addressed

- **Code Challenges**:
  - Annotated solution code with explanations of changes
  - Output examples showing correct behavior
  - Common errors and debugging tips

- **Ethics Reflection**:
  - Discussion rubric with key considerations (not "correct" answer)
  - Example perspectives (pro/con, multiple stakeholder views)
  - Related readings or case studies

**Placement**: All exercises grouped at end of each chapter under "## Practice Exercises" heading.

**Answer Key Delivery**: Hidden by default with "Show Answer" expandable section (Docusaurus `<details>` element) to prevent accidental spoilers.
```

---

### 1.6 Ethical Reflection Section Standards

**Add clarification to FR-002:**

```markdown
**FR-002 (Ethical Reflection Clarification)**: Each chapter's ethical reflection section MUST follow this structure:

**Length**: 200-400 words per chapter (embedded within chapter flow, not isolated at end)

**Structure**:
1. **Context** (50-100 words): Connect chapter's technical content to real-world deployment scenarios
   - Example: "As you've learned about VSLAM for navigation, consider how this technology enables autonomous vehicles..."

2. **Key Concerns** (100-150 words): Identify 2-3 specific ethical considerations
   - Examples: Safety risks (collision potential), Privacy (camera data collection), Bias (sensor limitations in diverse environments)
   - Cite relevant examples or case studies where applicable

3. **Reflection Questions** (50-100 words): Pose 2-3 prompts for critical thinking
   - Open-ended, no single correct answer
   - Encourage consideration of multiple stakeholders

4. **Resources** (minimal): 1-2 citations to ethics literature, news articles, or case studies
   - Must include at least 1 peer-reviewed source on AI/robotics ethics

**Integration**: Ethics content appears throughout chapter (not just one section at end):
- Introduce ethical considerations when relevant to technical concepts
- Reference ethics in exercise prompts
- Connect to Constitution Principle V: Ethics, Safety, Responsible Innovation
```

---

## Section 2: Missing Assumptions - Additions

**Add the following to the Assumptions section:**

### 2.1 Content Development Process

```markdown
- Content generated iteratively using Claude Code subagents with human review at chapter completion milestones.
- **Review Workflow** (3-pass per chapter):
  1. **Technical Accuracy Review**: Verify code examples, concept explanations, citations (subject matter expert or experienced practitioner)
  2. **Pedagogical Clarity Review**: Assess readability, learning progression, exercise quality (educator or instructional designer)
  3. **Ethical Integration Review**: Confirm ethics content is foundational, not superficial (ethics researcher or practitioner)
- Code examples tested in Docker containers with specified ROS 2/Gazebo/Isaac versions before inclusion (test results documented).
- Minimum 2 peer reviews per chapter by independent reviewers (not primary author).
- Errata and corrections tracked via GitHub Issues; critical fixes deployed via CI/CD within 48 hours.
```

---

### 2.2 Citation Style Details

```markdown
- **APA 7th Edition** format for all citations and references.
- **In-text citations**: Author-date format (Smith, 2023) or Smith (2023); multiple authors use "et al." for 3+.
- **References**: DOI or URL required for all sources; prefer DOI when available.
- **Software/Tools**: Cite official documentation or key papers, not just URLs
  - Example: "ROS 2 (Quigley et al., 2009; Open Robotics, 2023)"
- **Preprints**: ArXiv acceptable for cutting-edge research, but peer-reviewed sources prioritized for foundational claims.
- **Citation Management**: Use Zotero or Mendeley for reference tracking; export to BibTeX, convert to APA manually for Markdown.
- **Link Persistence**: Use DOI URLs (https://doi.org/...) or Wayback Machine archives for web sources to prevent link rot.
```

---

### 2.3 Audience Knowledge Level Baseline

```markdown
- **Prerequisite Knowledge** (documented explicitly in preface):
  - **Programming**: Completed introductory programming course; comfortable with Python (variables, functions, classes, basic I/O)
  - **Mathematics**: Linear algebra at undergraduate level (vectors, matrices, dot product, linear transformations); calculus not required but helpful
  - **Machine Learning**: Familiarity with basic ML concepts (training vs. inference, neural networks, loss functions) at introductory level; no deep learning expertise required
  - **Robotics**: No prior robotics or ROS experience required; textbook teaches from fundamentals

- **Target Proficiency Post-Textbook**:
  - Can design and simulate humanoid robot systems using ROS 2 + Gazebo/Isaac Sim
  - Understands Physical AI pipelines: perception → planning → action
  - Can implement Vision-Language-Action (VLA) models for robotic control tasks
  - Recognizes ethical considerations in embodied AI deployment and can articulate trade-offs
```

---

### 2.4 Revision and Update Policy

```markdown
- **Initial Version**: Represents snapshot at publication date (target: Q1 2026 or hackathon completion, whichever applies).
- **Version Numbering** (Semantic Versioning):
  - **Major updates** (v2.0, v3.0): New chapters, structural changes, curriculum revisions
  - **Minor updates** (v1.1, v1.2): Citation refreshes, new examples, expanded sections
  - **Patch updates** (v1.0.1, v1.0.2): Errata corrections, typo fixes, broken link repairs
- **Update Cadence**:
  - **Errata**: Tracked via GitHub Issues; critical fixes deployed within 48 hours; non-critical batched monthly
  - **Minor Updates**: Quarterly review cycle; updates deployed if substantial field advances warrant
  - **Major Updates**: Annual review to assess need for structural changes or new chapters
- **Changelog**: Maintained in `/CHANGELOG.md` with version, date, changes summary for transparency.
```

---

### 2.5 Content Chunk Segmentation for RAG

```markdown
- **Chunking Granularity**: Content chunked at section-level (H2 headings in Markdown) for vector indexing.
- **Chunk Size Target**: 300-800 words to balance context richness and retrieval precision; longer sections split at natural breakpoints (sub-sections, paragraph clusters).
- **Code Block Handling**: Code blocks embedded in parent section chunks with metadata tags (`language`, `framework`, `chapter`) for specialized retrieval.
- **Chunk Metadata** (per chunk):
  - `chapter_number`: Integer (1-15)
  - `section_title`: String (H2 heading text)
  - `part`: String (e.g., "Part 1: ROS 2")
  - `keywords`: Array of strings (extracted from section content)
  - `prerequisites`: Array of section IDs (sections student should read first)
- **Chunking Strategy Validation**: Tested to ensure 85% chatbot retrieval accuracy (SC-009) via evaluation set of 100 test queries across all chapters.
- **Re-chunking**: If retrieval accuracy falls below 80% in testing, adjust chunk size or add overlap between chunks.
```

---

### 2.6 Diagram Creation Workflow

```markdown
- **Tools**:
  - **Mermaid**: Flowcharts, sequence diagrams, state diagrams (embedded in Markdown)
  - **Excalidraw** (free web version): System architectures, conceptual diagrams, hand-drawn style visuals
  - **Draw.io** (free desktop/web): Complex technical diagrams, multi-layer architectures
- **File Management**:
  - Source files stored in `/assets/diagrams/chapterXX/` for version control
  - Export as SVG (preferred for scalability, accessibility) or PNG (fallback if SVG rendering issues)
  - Naming convention: `chXX-diagram-name.svg` (e.g., `ch03-ros2-communication-graph.svg`)
- **Accessibility Requirements**:
  - All diagrams MUST include descriptive alt text (minimum 30 words) explaining visual content for screen readers
  - Color palettes MUST meet WCAG AA contrast ratios (minimum 4.5:1 for text, 3:1 for graphical elements)
  - Diagrams MUST NOT rely on color alone to convey information (use patterns, labels, shapes)
- **Reuse**: Diagram components (icons, templates) stored in `/assets/diagram-components/` for consistency across chapters.
```

---

### 2.7 Personalization Content Variants

```markdown
- **Implementation Method**: Personalization via conditional rendering using Docusaurus custom components, not separate content versions (avoids duplication).

- **Experience Level Modes**:
  - **Beginner Mode**:
    - Hides advanced sections marked with `<AdvancedContent>` component
    - Expands explanatory callouts in `:::tip` admonitions
    - Shows glossary term definitions inline on hover

  - **Intermediate Mode (Default)**:
    - Shows all content as authored
    - Advanced sections visible but not emphasized

  - **Advanced Mode**:
    - Expands `<AdvancedContent>` sections automatically
    - Adds inline references to research papers (e.g., "See Smith et al., 2023 for details")
    - Includes optional mathematical derivations in collapsible sections

- **Content Coverage**: Personalization affects approximately 20-30% of chapter content (advanced sections, optional depth, derivations).

- **Toggle Persistence**: User preference stored in browser localStorage (authenticated users) or session storage (guests); persists across chapter navigation within session.
```

---

### 2.8 Urdu Translation Scope and Process

```markdown
- **Scope**:
  - All prose content translated to Urdu
  - Code comments remain in English (Urdu explanation added in paragraph before/after code block)
  - Technical terms (ROS 2, VSLAM, Isaac Sim, Qdrant) transliterated phonetically with English in parentheses on first use

- **Translation Process**:
  1. AI-assisted translation using Claude Code subagents with GPT-4 for Urdu generation
  2. Chapter-by-chapter approach; English version finalized before Urdu translation begins
  3. Human review by bilingual robotics/AI practitioners (minimum 2 reviewers per chapter)
  4. Back-translation sampling: 10% of content back-translated to English to verify technical accuracy

- **Quality Standards**:
  - **Technical Fidelity**: 95% accuracy for technical terminology (SC-007)
  - **Readability**: Urdu text flows naturally; not "word-for-word" translation where English idioms don't transfer
  - **Consistency**: Terminology database maintained to ensure consistent term translations across chapters

- **RTL Formatting**: CSS adjustments for right-to-left text direction; diagrams flipped horizontally if directional (e.g., flowcharts with arrows).
```

---

## Section 3: Incomplete Requirements - New Functional Requirements

**Add the following functional requirements after FR-033:**

### 3.1 RAG Chatbot Integration Details (FR-034 to FR-038)

```markdown
**FR-034 - Chatbot Widget Placement**: Chatbot widget MUST be embedded as a floating action button (FAB) in bottom-right corner of all pages. Widget MUST be:
- Collapsible to minimize screen space usage (icon-only state: 56x56px)
- Expandable to chat interface (default: 400x600px, resizable by user)
- Z-index above content but below critical accessibility controls
- Dismissible via close button or Escape key

**FR-035 - Selected Text Query Context**: When user highlights text and invokes chatbot, system MUST:
- Include selected text in query (maximum 2000 characters; prompt user to refine if exceeded)
- Include surrounding context (100 words before and after selection, or to nearest heading boundaries)
- Display selected text in chat interface for user confirmation before sending query

**FR-036 - Chatbot Response Citations**: Chatbot responses MUST include:
- Citation to source chapter/section (format: "Based on Chapter 8, Section 3: Isaac Sim Fundamentals")
- Confidence indicator if uncertainty detected (e.g., "This may not fully answer your question. See Chapter 8 for more details.")
- Link to source section (clicking opens chapter at relevant heading)

**FR-037 - Conversation History**: Chatbot MUST:
- Maintain conversation history within session (up to 10 message pairs: 10 user queries + 10 assistant responses)
- Show "Clear History" button to start fresh conversation
- Display message timestamps (relative: "2 minutes ago")
- Preserve history across page navigation within session (not persisted after browser close)

**FR-038 - Response Interaction Controls**: Each chatbot response MUST include:
- "Copy Response" button (copies response text to clipboard)
- Feedback buttons: Thumbs up/down for quality rating
- "Ask Follow-up" button (pre-fills input with "Can you clarify..." or similar)
- Feedback data logged (anonymously) for quality improvement
```

---

### 3.2 Code Example Implementation Details (FR-039 to FR-043)

```markdown
**FR-039 - Code Block Syntax Highlighting**: Code examples MUST use Docusaurus CodeBlock component with:
- Language-specific syntax highlighting (Python, YAML, XML for URDF, Bash for commands)
- Line numbers enabled for examples >10 lines
- File name displayed in code block header if relevant (e.g., "publisher_node.py")

**FR-040 - Copy Code Functionality**: Code examples MUST include:
- "Copy Code" button in top-right corner of code block
- Visual feedback on click (button text changes to "Copied!" for 2 seconds)
- Clipboard copy includes code content only (no line numbers)

**FR-041 - Multi-File Code Examples**: When code example spans multiple files, MUST use:
- Tabbed interface (Docusaurus Tabs component)
- Each tab labeled with file name (e.g., "publisher.py", "launch.yaml", "config.json")
- Default tab shows primary file (typically Python script)
- All tabs copyable independently

**FR-042 - Collapsible Long Code Examples**: Code examples exceeding 50 lines MUST:
- Be collapsible with "Show More/Less" toggle
- Show first 20 lines by default with "... (30 more lines)" indicator
- Expand to full code on click
- Copy button available in both collapsed and expanded states

**FR-043 - Code Example Metadata**: Each code example MUST include metadata displayed above code block:
- **Language**: Python, YAML, XML, Bash (rendered as tag/badge)
- **ROS Version**: e.g., "ROS 2 Humble" (if ROS-specific)
- **Tested Environment**: e.g., "Ubuntu 22.04, Python 3.10" (brief, not exhaustive)
- **Dependencies**: e.g., "Requires: rclpy, geometry_msgs" (if non-obvious)
```

---

### 3.3 Accessibility Testing and Validation (FR-044 to FR-048)

```markdown
**FR-044 - Automated Accessibility Testing**: All pages MUST:
- Pass axe DevTools automated scan with zero critical/serious violations before deployment
- Be tested with WAVE browser extension for visual accessibility audit
- Include accessibility test results in CI/CD pipeline (fail build if critical violations detected)

**FR-045 - Keyboard Navigation**: Keyboard navigation MUST support:
- **Tab**: Move forward through interactive elements (links, buttons, chatbot input, code copy buttons)
- **Shift+Tab**: Move backward through interactive elements
- **Enter**: Activate buttons, open chatbot, expand collapsible sections
- **Escape**: Close chatbot, collapse expanded sections, exit modals
- Focus order MUST follow logical reading order (top-to-bottom, left-to-right for LTR; right-to-left for RTL)

**FR-046 - Diagram Accessibility**: All diagrams MUST:
- Include descriptive alt text (minimum 30 words) explaining visual content for screen readers
- Alt text describes diagram purpose, key components, relationships (not just "diagram" or "image")
- Complex diagrams (>5 elements) include extended description in adjacent text or `<details>` element
- SVG diagrams include `<title>` and `<desc>` elements for enhanced screen reader support

**FR-047 - Chatbot Accessibility**: Chatbot widget MUST:
- Be keyboard-accessible with proper focus management (Tab into widget, Escape to close)
- Include ARIA labels and roles:
  - `role="dialog"` on chat container
  - `aria-label="Textbook AI Assistant"` on widget button
  - `aria-live="polite"` on message container for screen reader announcements
- Announce new messages to screen readers without interrupting user

**FR-048 - Focus Indicators**: Focus indicators MUST:
- Be clearly visible with minimum 3:1 contrast ratio against background (WCAG 2.1 Level AA)
- Use outline style distinct from default browser outline (custom design for consistency)
- Not be removed via CSS (`outline: none` prohibited unless custom indicator provided)
- Show on all interactive elements (links, buttons, form inputs, custom components)
```

---

### 3.4 Chapter Navigation and Structure (FR-049 to FR-052)

```markdown
**FR-049 - Breadcrumb Navigation**: Each chapter page MUST include breadcrumb navigation:
- Format: Home > Part [N] > Chapter [N]: [Title]
- Example: Home > Part 1: ROS 2 > Chapter 3: ROS 2 Architecture
- Breadcrumbs positioned at top of page, above chapter title
- Each breadcrumb segment clickable (navigates to respective page)
- Current page (chapter) non-clickable, styled differently (bold or different color)

**FR-050 - Chapter Pagination Controls**: Each chapter MUST include Previous/Next Chapter buttons:
- Positioned at both top (below breadcrumbs) and bottom (after exercises) of chapter content
- Button format: "← Previous: [Chapter N Title]" and "Next: [Chapter N Title] →"
- First chapter: no Previous button; Last chapter: no Next button
- Keyboard accessible (Tab + Enter) and clearly labeled for screen readers

**FR-051 - Sidebar Navigation**: Sidebar MUST show hierarchical navigation:
- **Structure**: Parts → Chapters → Major Sections (H2 headings)
- **Highlight**: Current chapter highlighted (different background color)
- **Expand/Collapse**: Parts collapsible; current part expanded by default
- **Sticky Positioning**: Sidebar scrolls with page on desktop; collapsible hamburger menu on mobile
- **Section Links**: H2 sections within current chapter shown as sub-items; clicking jumps to section

**FR-052 - Chapter Table of Contents**: Each chapter MUST include in-page Table of Contents:
- Positioned after learning objectives, before main content
- Lists all H2 sections with anchor links
- Format: Bulleted list or numbered list (consistent across chapters)
- Auto-generated from Markdown headings (Docusaurus `<TOCInline>` component or similar)
- Scrollspy optional but recommended (highlight current section as user scrolls)
```

---

### 3.5 Exercise and Answer Key Delivery (FR-053 to FR-056)

```markdown
**FR-053 - Exercise Placement**: Exercises MUST:
- Be grouped at end of each chapter under "## Practice Exercises" H2 heading
- Appear after all chapter content but before navigation buttons (Previous/Next Chapter)
- Use consistent numbering scheme: "Exercise 1.1" (Chapter.Exercise) for traceability

**FR-054 - Answer Key Interaction**: Answer keys MUST:
- Be hidden by default to prevent accidental spoilers
- Use Docusaurus `<details>` HTML element or custom "Show Answer" component
- Clicking "Show Answer" expands to reveal model answer inline
- State persists during session (once expanded, remains expanded on scroll or within-page navigation)
- Button label changes to "Hide Answer" when expanded

**FR-055 - Exercise Formatting**: Exercises MUST follow these formats:
- **Conceptual Questions**: Numbered list with questions in bold, space for written responses
  - Example: "**1. Explain the difference between nodes and topics in ROS 2.** (3-4 sentences)"
- **Code Challenges**: CodeBlock component with starting code, followed by instructions
  - Example: "**2. Modify the following code to publish at 5 Hz:**" [code block] "Test your changes and observe the output."
- **Ethics Reflections**: Docusaurus `:::info` admonition box with prompt
  - Example: ":::info Ethics Reflection\nConsider privacy implications...\n:::"

**FR-056 - Ethics Exercise Distinction**: Ethics reflection exercises MUST:
- Use distinct visual styling (Docusaurus `:::info` admonition with "Ethics Reflection" title)
- Appear as final exercise in each chapter (after conceptual and code exercises)
- Not have "correct" answers in answer key; instead provide discussion rubric with key considerations
- Encourage multiple perspectives (avoid prescriptive "right" answer)
```

---

## Section 4: Scope Conflicts - Resolutions

### 4.1 Audience Tier and Progressive Disclosure Strategy

**Add to Overview section (after current overview paragraph):**

```markdown
**Audience Tier Strategy**: This textbook employs progressive disclosure to serve multiple audience tiers simultaneously:

**Tier 1 - Beginner (Undergraduates, Bootcamp Students)**:
- Focus: Fundamentals, conceptual understanding, guided exercises
- Content: Core chapters at accessible level (Flesch-Kincaid 10-12)
- Advanced content hidden by default (via `<AdvancedContent>` component or Beginner personalization mode)

**Tier 2 - Intermediate (Graduate Students, Engineers Transitioning to Robotics) [DEFAULT]**:
- Focus: Balance theory and implementation, practical projects
- Content: All content visible; blend of concepts and hands-on code
- This tier represents the default presentation for all users

**Tier 3 - Advanced (Researchers, Experienced Practitioners)**:
- Focus: Research paper references, optimization techniques, cutting-edge methods
- Content: Includes `<AdvancedContent>` sections (expanded via Advanced personalization mode or manual toggle)
- Advanced sections marked with `:::advanced` admonitions; typically 20-30% of chapter content

**Implementation**:
- All chapters accessible at Tier 1/2 levels (default view)
- Tier 3 content marked with visual indicators (icon, color-coded admonition)
- Personalization toggle (for authenticated users) or manual expand/collapse controls advanced sections
- No content "locked"—all tiers can access all content, but default presentation favors Tier 2 (Intermediate)
```

**Add to Assumptions:**
```markdown
- Default audience tier is Intermediate (Tier 2): graduate-level students or professionals with programming/ML background entering robotics.
- Beginner-tier users expected to spend more time on early chapters; may skip advanced sections initially and return later.
- Advanced-tier users may skim foundational content and focus on advanced sections, research citations, and optimization techniques.
```

---

### 4.2 Depth vs. Breadth Strategy by Module

**Add to Overview section (after Audience Tier Strategy):**

```markdown
**Module Depth Strategy**: To balance breadth (survey of topics) with depth (hands-on skills), each module follows a tailored depth approach:

**Module 1 - ROS 2 (Chapters 3-5): Deep Dive**
- **Objective**: Readers can build and run ROS 2 nodes, publishers, subscribers, and services independently after completion
- **Approach**: Comprehensive coverage with multiple code examples, exercises, troubleshooting guides
- **Expected Outcome**: Practical proficiency—readers comfortable writing ROS 2 code from scratch

**Module 2 - Simulation (Chapters 6-7): Moderate Depth**
- **Objective**: Readers can set up Gazebo/Unity environments, understand physics engines, simulate sensors
- **Approach**: Sufficient detail to run simulations and modify parameters; references external resources for advanced topics
- **Expected Outcome**: Operational proficiency—readers can follow tutorials, adapt existing simulations

**Module 3 - NVIDIA Isaac (Chapters 8-12): Guided Overview**
- **Objective**: Readers understand Isaac ecosystem (Sim, ROS, perception stack), can follow official tutorials
- **Approach**: Conceptual foundations + guided walkthroughs; emphasizes "what's possible" over "how to build from scratch"
- **Expected Outcome**: Informed awareness—readers know Isaac capabilities, can explore further independently

**Module 4 - VLA (Chapters 13-15): Conceptual + Implementation Starter**
- **Objective**: Readers grasp VLA pipeline (voice → action), can modify existing VLA examples
- **Approach**: Theory of VLA models, annotated example project (Capstone Chapter 15), links to research papers
- **Expected Outcome**: Foundational understanding—readers equipped to explore VLA research, not train models from scratch

**Rationale**:
- Early modules (ROS 2, Simulation) provide deep hands-on skills as foundation for later modules
- Later modules (Isaac, VLA) leverage external resources (NVIDIA docs, research papers) due to rapidly evolving nature and scope constraints
- Readers exit textbook with strong ROS 2/simulation skills and informed pathways to advanced topics
```

---

### 4.3 Code Execution Model Clarification

**Add to Assumptions (clarify local vs. browser execution):**

```markdown
**Code Execution Model Clarification**:
- Code examples provided in textbook are for **local execution** on user's machine, not browser-based execution
- No in-browser IDEs, Jupyter notebooks, or cloud execution environments provided (these are Out of Scope)
- Users responsible for setting up ROS 2, Gazebo, Isaac Sim environments per setup guides (Appendix A: Environment Setup)
- Code examples tested by authors in Docker containers with pinned dependency versions to ensure reproducibility
- Docker images (optional) may be shared separately via GitHub registry or Docker Hub, but building/running Docker containers is not required (users may install natively)
- "Runnable code" means: executes successfully in documented environment (versions specified), produces expected output

**Distinction from "Out of Scope" Live Execution**:
- **Out of Scope**: Browser-based code editors, sandboxes (e.g., CodeSandbox, Replit), cloud notebooks (e.g., Colab)
- **In Scope**: Code listings in textbook, instructions to run locally, expected outputs, troubleshooting local setups
```

---

## Section 5: Implementation Checklist

**Before proceeding to `/sp.plan`, the following updates MUST be applied to the specification:**

### 5.1 Update Required Sections

- [ ] Replace FR-003 with new hardware overview detail levels (Section 1.1)
- [ ] Add FR-002a (Code Example Standards) after FR-002 (Section 1.2)
- [ ] Add FR-002b (Simulation Exercise Format) after FR-002a (Section 1.3)
- [ ] Replace FR-005 and SC-008 with word count allocation (Section 1.4)
- [ ] Add FR-002c (Exercise Structure) after FR-002b (Section 1.5)
- [ ] Update FR-002 with ethical reflection clarification (Section 1.6)
- [ ] Add 8 new assumption blocks to Assumptions section (Section 2.1-2.8)
- [ ] Add FR-034 to FR-056 (23 new requirements) after FR-033 (Sections 3.1-3.5)
- [ ] Add Audience Tier Strategy to Overview (Section 4.1)
- [ ] Add Module Depth Strategy to Overview (Section 4.2)
- [ ] Add Code Execution Model Clarification to Assumptions (Section 4.3)

### 5.2 Validate Consistency

- [ ] Verify no conflicting requirements between original spec and amendments
- [ ] Ensure all new FRs have corresponding success criteria or validation methods
- [ ] Check that all ambiguous terms from Section 1 are now clearly defined
- [ ] Confirm all missing assumptions from Section 2 are now documented

### 5.3 Update Cross-References

- [ ] Update User Story 6 acceptance criteria to reference FR-039 to FR-043 (code examples)
- [ ] Update SC-008 to reflect new word count allocation methodology
- [ ] Ensure chatbot user stories reference FR-034 to FR-038
- [ ] Link exercise requirements (FR-053 to FR-056) to relevant user stories

---

## Approval and Next Steps

**Status**: Pending Review

**Recommended Action**:
1. Review all clarifications and amendments in this document
2. Approve or request modifications to specific sections
3. Once approved, apply updates to main specification (`specs/001-physical-ai-robotics/spec.md`)
4. Proceed to `/sp.plan` with clarified specification

**Questions or Concerns**: Document any remaining ambiguities or conflicts before planning phase.
