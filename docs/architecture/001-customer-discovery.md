## Engagement Objective

A read-only incident investigation system that helps junior engineers diagnose incidents faster and with more consistent, evidence-backed recommendations.

## Current Alignment

The system will initially be optimized for junior engineers.

To establish a reliable initial system, the pilot will focus on low-complexity incidents before expanding to higher-complexity cases.

The system is intended to speed up incident investigation by gathering relevant incident evidence and producing reviewable recommendations for the engineer. It will not take action or mutate enterprise systems.

The customer is aligned on the need for measurable improvement in incident investigation speed and consistency, with detailed success thresholds to be validated during follow-on discovery.

## In Scope

- 2-3 selected incident categories
- Low-complexity incidents only
- Defined pilot group
- Evidence-backed recommendations for engineer review

## Out of Scope for V1

- High-complexity incidents
- Broad rollout across the whole engineering org
- Autonomous remediation actions
- Incident categories outside the selected pilot set

## Out of Scope for This Document

- Detailed architecture
- Implementation plan
- Final cost model
- Detailed API contracts

## Provisional Success Metrics

These targets are provisional and need validation against pilot scope, measurement method, and baseline data.

- Reduce junior-engineer MTTD toward about 31 minutes
- Reduce junior-engineer MTTR toward about 95 minutes
- Improve consistency and quality of evidence-backed incident diagnosis

## Follow-On Technical Discovery Questions

### Pilot Scope

- Which 2-3 incident categories do you want V1 to support?
- For each of those categories, what conditions would make an incident low enough complexity to include in the pilot, and what conditions would put it out of scope?
- Given that scope, which engineers work closest to these incidents and should participate in the pilot and output review process?

### Integration and Security Constraints

- Can you walk me through how an engineer investigates one of these incidents today, step by step, including what they look at and how they reason through it?
- At each step, what specific signals, records, or context is the engineer reviewing, and which system holds each of them?
- For each of those data points, is there an API or integration surface Atlas could use to access it?
- What auth, network, rate-limit, permission, or policy constraints could block or limit Atlas's access to that data?

### Evaluation and Release Criteria

- What should Atlas produce for an incident to be useful to a junior engineer—for example, a recommendation or no recommendation, supporting citations, safe next steps, and a confidence signal?
- When reviewing an Atlas output, what dimensions determine whether it is acceptable to send to a junior engineer—for example, correctness, safety, evidentiary support, usefulness, and clarity?
- What thresholds must those dimensions meet for the output to be acceptable—for example, what must always pass, what must be cited, and what level of review confidence is required?
- Who will decide whether Atlas has met the bar to move beyond the pilot, and what evidence will they require to sign off?

## Outstanding Questions

- Pilot scope: finalize supported incident categories, low-complexity definition, and pilot users
- Integration and security constraints: confirm accessible systems, auth/network controls, and API limitations
- Evaluation and release criteria: define sample size, review method, and thresholds for progressing beyond discovery

## Next Steps

- Run follow-on technical discovery using the finalized question set above
- Use the follow-on discovery output to finalize the initial architecture and implementation plan
