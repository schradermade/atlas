# Project Atlas — Engineering Backlog

## Week 1 — Discovery and Foundations

Estimated engineering time: 10 hours

### ATL-001 — Customer Discovery

Status: In Progress
Estimate: 1 hour

Acceptance criteria:

- Identify customer business objectives.
- Identify stakeholders.
- Document functional requirements.
- Document non-functional requirements.
- Identify security constraints.
- Define measurable success criteria.
- Identify unresolved customer questions.

Progress notes:

- Initial customer discovery one-pager drafted at `docs/architecture/001-customer-discovery.md`.
- Follow-on technical discovery question set is now drafted and ordered.
- Remaining work: run the follow-on discovery and confirm pilot scope, integration/security constraints, and evaluation/release criteria.
- Discovery sequencing for the follow-on session is now clarified: pilot scope first, integration/security constraints second, evaluation/release criteria last.
- Recommendation guidance is now clearer: Atlas should provide evidence-backed recommendations and safe next steps for human review rather than direct destructive actions.
- Evaluation framing is now clearer: define output shape first, then evaluation dimensions, then thresholds, then sign-off authority.

### ATL-002 — Initial System Design

Status: Pending
Estimate: 2 hours
Dependency: ATL-001

Acceptance criteria:

- Produce initial architecture diagram.
- Define system boundaries.
- Identify core components.
- Document request lifecycle.
- Justify technology choices.
- Identify architectural tradeoffs.

### ATL-003 — Repository and Environment

Status: Complete
Estimate: 1 hour

Acceptance criteria:

- Initialize Git repository.
- Establish reproducible Python environment.
- Configure AI collaboration instructions.
- Establish persistent project documentation.
- Create remote GitHub repository.
- Push initial commit.

Verified completion notes:

- Persistent project documentation populated.
- GitHub repository created at `github.com/schradermade/atlas`.
- Initial commit `a7f87d6` successfully pushed.
- Local `main` and `origin/main` synchronized.

### ATL-004 — Backend Foundation

Status: Pending
Estimate: 3 hours
Dependencies: ATL-002, ATL-003

Acceptance criteria:

- Independently implement FastAPI application.
- Establish modular application structure.
- Implement health endpoint.
- Implement configuration management.
- Implement structured logging.
- Implement basic error handling.
- Demonstrate asynchronous request handling.

### ATL-005 — Testing and CI

Status: Pending
Estimate: 2 hours
Dependency: ATL-004

Acceptance criteria:

- Establish automated testing framework.
- Test successful and unsuccessful requests.
- Configure linting and formatting.
- Establish GitHub Actions workflow.
- Verify automated checks pass.

### ATL-006 — Engineering Review

Status: Pending
Estimate: 1 hour
Dependencies: ATL-004, ATL-005

Acceptance criteria:

- Demonstrate working backend.
- Explain architectural decisions.
- Identify technical debt.
- Review implementation quality.
- Update project documentation.
- Complete weekly technical assessment.
