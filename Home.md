<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BizEra Agent Delivery Framework — BADF</h1><blockquote><p><strong>Governed autonomous software delivery from product intent to production, operations, assurance, and reusable learning.</strong></p></blockquote><p>Welcome to the <strong>BizEra Agent Delivery Framework (BADF)</strong> Wiki.</p><p>BADF is a repository-native governance and delivery framework for AI and agentic engineering teams. It is designed to move an authorized product idea through a controlled lifecycle from <strong>PRD → architecture → implementation → verification → release → production → operations → learning</strong>, while preserving authority boundaries, evidence, traceability, security, and deterministic gates.</p><hr><h2>What BADF Is</h2><p>BADF is not a single coding agent and not an unrestricted autonomous development system.</p><p>It is an <strong>engineering control plane</strong> governing how human and agentic actors may:</p><ul><li><p>accept and classify demand;</p></li><li><p>research and design solutions;</p></li><li><p>plan controlled work;</p></li><li><p>implement software;</p></li><li><p>review and independently verify changes;</p></li><li><p>produce evidence;</p></li><li><p>authorize lifecycle transitions;</p></li><li><p>merge and release software;</p></li><li><p>deploy and observe production;</p></li><li><p>recover and roll back;</p></li><li><p>capture learning;</p></li><li><p>validate and activate reusable skills.</p></li></ul><p>The core operating principle is:</p><blockquote><p><strong>Agents reason and execute. Policy controls authority. Evidence proves. Gates decide.</strong></p></blockquote><hr><h2>BADF Lifecycle</h2><p>BADF currently defines <strong>15 lifecycle gates — G00 through G14</strong>.</p><pre><code class="language-text">Demand / Product Intent
        │
        ▼
G00  Intake &amp; Authority
        │
        ▼
     Product / PRD
        │
        ▼
     Requirements
        │
        ▼
     Architecture
        │
        ▼
     Solution Design
        │
        ▼
     Security Design
        │
        ▼
     Implementation Planning
        │
        ▼
     Build
        │
        ▼
     Engineering Verification
        │
        ▼
     Release Validation
        │
        ▼
     UAT / Acceptance
        │
        ▼
     Production Readiness
        │
        ▼
     Deployment
        │
        ▼
     Operations / Assurance
        │
        ▼
     Learning &amp; Closure
</code></pre><p>A capability does not advance merely because work exists.</p><p><strong>Evidence → Gate Decision → Authority → Transition</strong></p><hr><h1>Start Here</h1><h2>1. Operating Model</h2><p>Understand how BADF separates:</p><ul><li><p>demand;</p></li><li><p>authority;</p></li><li><p>engineering;</p></li><li><p>independent assurance;</p></li><li><p>evidence;</p></li><li><p>lifecycle state;</p></li><li><p>release;</p></li><li><p>operations;</p></li><li><p>learning.</p></li></ul><p><strong>Canonical source:</strong> <code inline="">docs/00-operating-model.md</code></p><hr><h2>2. Lifecycle Gates</h2><p>Understand the controlled <code inline="">G00–G14</code> progression and the evidence required to move between stages.</p><p><strong>Canonical source:</strong> <code inline="">docs/01-lifecycle-gates.md</code></p><hr><h2>3. Engineering Loop</h2><p>BADF uses a governed engineering loop rather than unrestricted agent iteration.</p><p>Typical flow:</p><pre><code class="language-text">Receive
→ Resolve Context
→ Research
→ Plan
→ Claim Authority
→ Isolate
→ Baseline
→ Test First
→ Implement
→ Verify
→ Review
→ Reconcile
→ Package Evidence
→ Handoff
</code></pre><p><strong>Canonical source:</strong> <code inline="">docs/02-engineering-loop.md</code></p><hr><h2>4. Authority &amp; Agent Councils</h2><p>BADF separates intelligence from authority.</p><p>Agent Councils can provide independent perspectives and machine ballots, but no collection of agents automatically receives authority merely through consensus.</p><p>BADF applies principles including:</p><ul><li><p>No Authority, No Action</p></li><li><p>Deny by Default</p></li><li><p>Bounded Delegation</p></li><li><p>No Self-Approval</p></li><li><p>Separation of Duties</p></li><li><p>Evidence Before Transition</p></li><li><p>Reversible by Default</p></li></ul><p><strong>Canonical source:</strong> <code inline="">docs/03-authority-and-agent-councils.md</code></p><hr><h2>5. Memory &amp; Context</h2><p>BADF maintains controlled continuity across engineering sessions without allowing memory to become undeclared authority.</p><p><strong>Canonical source:</strong> <code inline="">docs/04-memory-and-context.md</code></p><hr><h2>6. Evidence &amp; Provenance</h2><p>BADF treats evidence as a first-class engineering artifact.</p><p>A target traceability chain should be reconstructable as:</p><pre><code class="language-text">Demand
→ Requirement
→ Work Package
→ Branch
→ Commit
→ Review
→ Test
→ Evidence
→ Gate Decision
→ Release Artifact
→ Deployment
→ Runtime Observation
→ Learning
</code></pre><p><strong>Canonical source:</strong> <code inline="">docs/05-evidence-and-provenance.md</code></p><hr><h2>7. Sessions, Handoffs &amp; Recovery</h2><p>Long-running autonomous engineering requires durable execution state, explicit handoffs, recovery, replay safety, and bounded retries.</p><p><strong>Canonical source:</strong> <code inline="">docs/06-sessions-handoffs-recovery.md</code></p><hr><h2>8. Skills</h2><p>BADF Skills are governed capabilities.</p><p>A skill does not gain production authority merely because it exists.</p><p>Expected maturity progression follows controlled validation before operational activation.</p><p><strong>Canonical source:</strong> <code inline="">docs/07-skills-governance.md</code></p><hr><h2>9. MCP &amp; Tools</h2><p>Tools and MCP integrations are governed as capability surfaces, not assumed agent privileges.</p><p><strong>Canonical source:</strong> <code inline="">docs/08-mcp-and-tools.md</code></p><hr><h2>10. Security &amp; Supply Chain</h2><p>BADF integrates security into architecture, implementation, evidence, dependency governance, build integrity, and release controls.</p><p><strong>Canonical source:</strong> <code inline="">docs/09-security-supply-chain.md</code></p><hr><h2>11. Quality &amp; Testing</h2><p>BADF expects controls to be demonstrated adversarially—not merely through tests confirming the implementation the author expected.</p><p>Key engineering disciplines include:</p><ul><li><p>failing-first tests;</p></li><li><p>positive and negative controls;</p></li><li><p>independent verification;</p></li><li><p>mutation testing where appropriate;</p></li><li><p>adversarial acceptance criteria;</p></li><li><p>regression protection.</p></li></ul><p><strong>Canonical source:</strong> <code inline="">docs/10-quality-testing.md</code></p><hr><h2>12. Release &amp; Production</h2><p>Build completion is not production authorization.</p><p>BADF separates:</p><pre><code class="language-text">BUILT
≠ VERIFIED
≠ VALIDATED
≠ ACCEPTED
≠ PRODUCTION_READY
≠ AUTHORIZED
≠ DEPLOYED
</code></pre><p><strong>Canonical source:</strong> <code inline="">docs/11-release-production.md</code></p><hr><h2>13. Operations &amp; Learning</h2><p>BADF continues beyond deployment.</p><p>Production outcomes feed controlled:</p><pre><code class="language-text">Observe
→ Detect
→ Recover
→ Analyse
→ Learn
→ Validate Knowledge
→ Candidate Skill
→ Governed Registry
</code></pre><p>Learning never automatically expands authority.</p><p><strong>Canonical source:</strong> <code inline="">docs/12-operations-learning.md</code></p><hr><h2>14. Artifact Model</h2><p>BADF uses machine-readable contracts for work packages, sessions, evidence, gate dossiers, authority, lifecycle state, and related governance artifacts.</p><p><strong>Canonical source:</strong> <code inline="">docs/13-artifact-model.md</code></p><hr><h2>15. Agentic Engineer Team</h2><p>BADF is evolving toward a governed <strong>Agentic Engineer Team</strong> capable of self-building BADF and delivering external projects while maintaining independent engineering, QA, review, security, release, and authority responsibilities.</p><p><strong>Canonical source:</strong> <code inline="">docs/14-agentic-engineer-team.md</code></p><hr><h1><code inline="">badf init</code></h1><p>BADF is designed to govern external repositories as well as itself.</p><pre><code class="language-bash">badf init &lt;intent&gt;
</code></pre><p>initializes the bounded BADF control plane for a project.</p><p>The target project receives the governed BADF instance structures required to enter the lifecycle without allowing initialization itself to become an authority grant.</p><p>A new project begins at <strong>G00</strong>.</p><hr><h1>Repository Map</h1>
Surface | Responsibility
-- | --
AGENTS.md | Repository-wide agent operating charter
docs/ | Normative operating policies and lifecycle guidance
badf/ | Machine-readable lifecycle, authority, tool, MCP and skill registries
schemas/ | Governance artifact contracts
templates/ | Controlled artifact templates
scripts/ | Deterministic BADF validation and enforcement
tests/ | Regression and control verification
skills/ | Governed BADF skill sources
.github/workflows/ | Continuous enforcement

<hr><h1>Roadmap</h1><p>BADF's strategic progression is:</p><pre><code class="language-text">Governance Foundation
        ↓
Deterministic Lifecycle
        ↓
Governed Skills
        ↓
Independent Agent Council
        ↓
Agentic Engineer Team
        ↓
Durable Autonomous Execution
        ↓
badf init
        ↓
Self-Building BADF
        ↓
External Project Delivery
        ↓
Production Autonomous Delivery
</code></pre><p>Milestones should describe <strong>outcomes</strong>, while Issues and Work Packages describe the controlled work required to achieve them.</p><hr><h1>Current Strategic Milestone</h1><h2>BADF M1 — Autonomous Engineering Control Plane</h2><p>Objective:</p><blockquote><p>Establish the minimum enterprise-grade control plane required for BADF to safely self-build and execute governed autonomous engineering work.</p></blockquote><p>Primary control domains:</p><ul><li><p>durable workflow and effect execution;</p></li><li><p>verifiable agent/operator identity;</p></li><li><p>separation of duties;</p></li><li><p>deterministic authority enforcement;</p></li><li><p>evidence integrity;</p></li><li><p>replay and recovery safety;</p></li><li><p>governance-schema integrity;</p></li><li><p>lifecycle closure;</p></li><li><p>adversarial verification.</p></li></ul><hr><h1>Project Status</h1><p>BADF status should be interpreted from authoritative repository evidence rather than manually asserted Wiki text.</p><p>Use:</p><ul><li><p><strong>Issues</strong> — demand, defects and governed work;</p></li><li><p><strong>Milestones</strong> — outcome progress;</p></li><li><p><strong>Pull Requests</strong> — candidate changes and verification;</p></li><li><p><strong>GitHub Actions</strong> — continuous validation;</p></li><li><p><strong>Work Packages</strong> — governed execution units;</p></li><li><p><strong>Gate dossiers</strong> — lifecycle transition evidence;</p></li><li><p><strong>Machine-readable registries</strong> — authoritative capability and lifecycle state.</p></li></ul><p>The Wiki summarizes those surfaces. It does not override them.</p><hr><h1>Source-of-Truth Rule</h1><blockquote><p><strong>The BADF Wiki is informative, navigational, and explanatory. It is not a normative authority surface.</strong></p></blockquote><p>If Wiki content conflicts with:</p><ol><li><p><code inline="">AGENTS.md</code>;</p></li><li><p>normative <code inline="">docs/</code>;</p></li><li><p>machine-readable BADF contracts or registries;</p></li><li><p>schemas;</p></li><li><p>deterministic validators;</p></li><li><p>signed/recorded gate evidence;</p></li></ol><p>the repository-controlled authoritative source wins.</p><p>A Wiki edit cannot:</p><ul><li><p>grant authority;</p></li><li><p>change lifecycle state;</p></li><li><p>approve a gate;</p></li><li><p>activate a skill;</p></li><li><p>waive a security finding;</p></li><li><p>authorize production;</p></li><li><p>alter an evidence record.</p></li></ul><hr><h1>Recommended Wiki Pages</h1><pre><code class="language-text">Home
│
├── Getting Started
│   ├── What is BADF?
│   ├── Quick Start
│   └── badf init
│
├── Architecture
│   ├── Operating Model
│   ├── Control Plane
│   ├── Agentic Engineer Team
│   └── Agent Council
│
├── Lifecycle
│   ├── G00–G14 Overview
│   ├── Engineering Loop
│   ├── Gate Decisions
│   └── Evidence Chain
│
├── Governance
│   ├── Authority Model
│   ├── Separation of Duties
│   ├── Work Packages
│   ├── Git &amp; Pull Requests
│   └── Policy Enforcement
│
├── Capabilities
│   ├── Skills
│   ├── MCP &amp; Tools
│   ├── Research
│   ├── Security
│   ├── Verification
│   └── Release
│
├── Delivery
│   ├── PRD → Production
│   ├── Production Readiness
│   ├── Deployment
│   └── Operations
│
├── Project Management
│   ├── Roadmap
│   ├── Milestones
│   ├── Current Status
│   └── Known Limitations
│
└── Contributing
    ├── Development Workflow
    ├── Issue → WP → PR
    ├── Review Standards
    └── Governance Change Process
</code></pre><hr><h1>Contributing</h1><p>BADF follows controlled contribution rather than untracked repository mutation.</p><p>The expected path is:</p><pre><code class="language-text">Demand / Issue
→ Authorized Work Package
→ Branch
→ Implementation
→ Verification
→ Pull Request
→ Independent Review
→ Evidence
→ Authorized Merge
→ Reconciliation
→ Learning
</code></pre><p><strong>No ticket, no governed work.</strong></p><hr><h2>BADF</h2><p><strong>BizEra Agent Delivery Framework</strong></p><p><strong>Governed autonomy. Deterministic gates. Evidence-bound delivery.</strong></p></body></html><!--EndFragment-->
</body>
</html>
