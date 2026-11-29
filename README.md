# Project Atlas

Atlas is an enterprise AI incident investigation system in development. It is designed to help junior engineers resolve low-complexity incidents faster by assembling relevant context, surfacing evidence-backed recommendations, and presenting safe next steps for human review.

## Overview

Atlas simulates a real enterprise AI deployment engagement from discovery through design, implementation, evaluation, and operational hardening.

The initial use case is a read-only incident investigation workflow that gathers context from enterprise systems, identifies likely causes, and produces cited recommendations without taking direct remediation actions.

## Problem

Junior engineers often lose time during incident response figuring out where to look, which signals matter, and what evidence they can trust.

Key challenges include:

- Context is fragmented across tickets, telemetry, runbooks, and internal documentation
- Investigation quality varies with experience
- Resolution speed depends heavily on access to senior engineer judgment

## Solution

Atlas is being designed to:

- Aggregate relevant incident context from enterprise systems
- Retrieve supporting evidence from approved knowledge sources
- Generate evidence-backed recommendations with citations
- Present safe next steps for human review within a read-only boundary
- Support evaluation against defined quality and safety criteria

## Current Status

Atlas is currently in the customer discovery and architecture phase.

The repository contains the project specification, study plan, discovery artifacts, and learning materials that guide the build. The production service is intentionally staged behind discovery, architecture validation, and engineering competency goals.

## Repository Structure

- `PROJECT_ATLAS_MASTER_SPECIFICATION.md` — master project specification
- `PROJECT_ATLAS_STUDY_PLAN.md` — residency curriculum and study workflow
- `AGENTS.md` — collaboration and mentoring rules for AI-assisted work
- `docs/PROJECT_CONTEXT.md` — project mission, customer context, and guiding principles
- `docs/PROGRESS.md` — verified progress, technical decisions, and next steps
- `docs/BACKLOG.md` — engineering assignments and planned work
- `docs/architecture/` — architecture notes and discovery deliverables
- `docs/discovery/` — discovery transcripts and related materials
- `docs/learning/` — reusable study guides and learning references

## Getting Started

Clone the repository and review the core project documents first:

```bash
git clone git@github.com:schradermade/atlas.git
cd atlas
```

Recommended reading order:

1. `PROJECT_ATLAS_MASTER_SPECIFICATION.md`
2. `docs/PROJECT_CONTEXT.md`
3. `docs/PROGRESS.md`
4. `docs/BACKLOG.md`

## Status Note

This project is under active development. Current materials primarily reflect discovery, architecture planning, and engineering preparation rather than a completed application.
