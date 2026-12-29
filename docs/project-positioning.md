# TeachOrbit — Project Positioning and Repository Metadata

This document records the proposed product position and public discovery metadata for TeachOrbit. Keep it aligned with the [README](../README.md) and [product-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

TeachOrbit is a proposed university teaching and assessment workspace for instructor-led course planning, assignments and projects, assessment criteria, feedback, and class-level learning insight.

**Maturity:** candidate concept; product implementation and release are deferred. The repository is an engineering foundation, not a functioning learning-management or assessment service.

**Naming status:** TeachOrbit is provisional and not legally or commercially cleared. Naming clearance is a readiness gate.

## The problem space

Instructors may need to coordinate course and session plans, learning outcomes, assignments, assessment criteria, feedback, and evidence about class learning. These activities can be distributed across separate systems and documents, making it difficult to preserve traceability between intended learning, assessment, feedback, and educator decisions.

A useful workspace would need to support educators without replacing their academic judgment or presenting incomplete activity data as a definitive measure of learning.

The primary buyer, institution type, teaching context, and first validated instructor workflow remain undecided.

## Proposed capability

Subject to educator and institutional evidence, the concept may support:

- Course and session planning aligned with explicit learning outcomes.
- Assignment and project design with transparent assessment criteria.
- Feedback workflows that help educators provide actionable guidance.
- Review of class-level learning evidence and potential gaps.
- Traceable educator review, moderation, and academic decisions.

These are proposed workflow areas, not shipped capabilities. The pedagogical model, course structures, assessment types, and initial user journey must be validated rather than inferred from the repository name.

## Academic authority and integrity

Educators retain final authority over grading, progression, accommodations, feedback, and consequential academic decisions. TeachOrbit is not proposed as an autonomous grading or student-progression system.

Any future AI assistance needs explicit policies for permitted assistance, authorship, attribution, plagiarism concerns, and assessment design. A generated signal must not be presented as proof of misconduct, competence, or learning achievement without validated evidence and human review.

Assessment validity must be demonstrated for each intended use. Rubric consistency, inter-rater reliability, bias/error analysis, and reproducible evaluation are prerequisites for stronger claims.

## Student-data privacy and accessibility

Student records, submissions, feedback, accommodations, and learning evidence require explicit data rights and institutional authorization. A future implementation must address privacy, consent, tenant isolation, role-based access, data minimization, retention/deletion, export, audit, and breach response.

Accessibility, accommodations, localization, and support for diverse learning needs must be built into the product and assessment model. Accessibility cannot be treated as a later presentation-layer enhancement.

## Intended audience

Candidate users may include instructors, teaching teams, departments, and institutional academic leaders. These are exploratory audiences, not confirmed customers or validated buyers.

Institution type, course model, teaching discipline, assessment practices, procurement path, and the first measurable workflow require direct validation.

## What TeachOrbit is not

- Not a currently operating learning-management or assessment service.
- Not an autonomous high-stakes grading or student-progression system.
- Not proof of academic misconduct or plagiarism.
- Not a guarantee of learning improvement or assessment validity.
- Not a substitute for educator judgment or institutional academic governance.
- Not an approved institutional integration or a legally cleared brand.

## Readiness gates

Implementation remains **DEFER** until all material prerequisites are evidenced:

1. A named accountable owner and validated instructor, department, and institutional buyer workflows.
2. A defined pedagogical model, course/session structures, learning outcomes, assessment rubrics, and educator review process.
3. Explicit academic-integrity rules for AI assistance, plagiarism/attribution, authorship, and assessment design.
4. Educator authority over grading, progression, accommodations, feedback, and consequential academic decisions.
5. Student-data rights/governance, privacy, consent, tenant isolation, role access, retention/deletion, export, audit, and incident response.
6. Accessibility, accommodations, localization, and support for diverse learning needs.
7. Validated assessment criteria, permissioned fixtures, inter-rater reliability, bias/error analysis, and reproducible learning-outcome evaluation.
8. Non-overlap analysis against document, knowledge, learning-assessment, experimentation, competency, and AI-evaluation capabilities.
9. An approved distribution/support model and legally reviewed naming strategy.

## Deferred decisions

Do not infer the following from the repository name or engineering scaffold:

- Primary buyer, institution type, teaching discipline, and first workflow.
- Pedagogical model, course/session hierarchy, and learning-outcome representation.
- Assessment types, rubric semantics, moderation, and feedback policy.
- AI assistance boundaries, authorship/attribution policy, and academic-integrity process.
- Student-data sources, rights, consent, retention, and institutional security requirements.
- Accessibility and accommodation requirements for the target institutions.
- Distribution, support, integration, and final brand.

## Recommended GitHub About metadata

### Description

Proposed description:

> University teaching and assessment workspace concept for course planning, assignments, educator feedback, and learning insight.

This describes the proposed scope only; it must not imply that teaching or assessment workflows are implemented.

### Website

Do not set a separate website until a dedicated, maintained TeachOrbit documentation site or demo exists.

### Topics

Suggested topics after product and naming validation:

- `education-technology`
- `higher-education`
- `course-planning`
- `assessment-design`
- `educator-tools`
- `learning-outcomes`
- `academic-integrity`

Revisit topics when verified public capabilities change. Avoid tags implying automated grading, validated learning gains, or misconduct detection.

## Public messaging

**Short:** A proposed workspace for instructor-led teaching and assessment workflows.

**Medium:** TeachOrbit explores connected course planning, assignments, assessment criteria, educator feedback, and class-level learning insight while keeping academic judgment with educators.

**Technical differentiator to validate:** Traceable links between learning outcomes, assessment criteria, feedback, and educator decisions may help teaching teams review the learning process. This remains a hypothesis until validated workflows, permissioned data, and reproducible assessment evidence exist.

## Evidence required for stronger claims

Do not claim assessment validity, grading accuracy, learning improvement, academic-integrity detection accuracy, institutional approval, or customer adoption without corresponding evidence. Permissioned evaluation, inter-rater reliability, bias/error analysis, accessibility validation, privacy/security review, and educator governance are prerequisites.
