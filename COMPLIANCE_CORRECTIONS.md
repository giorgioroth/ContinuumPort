# Corrections to the compliance documents

**Date:** 24 December 2026  
**Status:** Informative

This note records where two published compliance documents claim more than they establish, or leave their scope unclear. Both documents remain unchanged. This note does not amend their requirements. A change to the frozen canon needs a new normative identifier, as [Project Status](1.%20PROJECT_STATUS.md) states.

The texts discussed here are those at commit [`791c80d`](https://github.com/giorgioroth/ContinuumPort/tree/791c80d006ed26f8fb942ed343af71a9481e44a0).

## One name, different components

| Document | Published | What it describes |
| --- | --- | --- |
| [spec/regen-engine.md](spec/regen-engine.md) (Draft) | 25 December 2025 | A stateless component that prepares CP-Core context for a model |
| [COMPLIANCE.md](COMPLIANCE.md) | 5 January 2026 | An engine that resumes work from CP-Core |
| [REGEN-COMPLIANCE-v1.md](REGEN-COMPLIANCE-v1.md) | 13 April 2026 | The execution kernel: atomicity, snapshot isolation, determinism |

All three use the name *Regen Engine* or *Regen*. Each gives its own “if and only if” definition of compliance, without saying that the others describe something different. Meeting one definition does not establish another. [Design Rationale](DESIGN_RATIONALE.md#preparing-context-and-authorizing-action) explains the difference between preparing context and authorizing action.

## COMPLIANCE.md

- **§1 and §4 — what counts as compliant.** §2 makes every listed requirement mandatory. The “if and only if” in §1 leaves some of them out, including transport neutrality (R5). Failing the test in §4 shows that an engine is not compliant. Passing it does not show that it is.
- **R1 — absence and approval.** Read literally, R1 treats an engine as non-compliant when it stops because the author's approval is missing. The rule should concern dependence on the author as the author: a successor should not need that person to explain the work. Checking approval from whoever legitimately holds that authority is a different matter, even when that person is the author.
- **R2 — context and authority.** Two systems can receive the same capsule while permission is valid in one and revoked in the other. The correct outcomes differ, and the capsule alone cannot tell them apart. CP-Core can be the source of the work context. It cannot be the only source for current authority.
- **R4 — replacing the model.** This is a requirement, not a demonstrated result. Testing it first needs a definition of semantic loss, because two systems can continue the same work without producing identical results.
- **R7 — recording approvals.** An audit record can refer to a role, a key, or an authorization without naming a person. R7 does not say whether a lasting identifier that can be linked to a person counts as user identity. That question remains open.
- **§5 — what compliance can promise.** Compliance describes a system as it was checked. The system can be changed later. The claims “cannot” and “irreversible by design” are not supported.

[CP-NORM-A01](docs/normative/CP-NORM-A01.md) contains similar wording on author absence and irreversibility. It is marked frozen and is not changed here.

## REGEN-COMPLIANCE-v1.md

- **§4 and §7 — what the test suite shows.** §4 requires the invariants to hold for all executions. Running the suite cannot show that by itself. A passing run shows that the tested cases passed under the recorded conditions. The full suite is private, so the check cannot be repeated from the public files alone.

These corrections concern the documentation. They do not report a defect in the kernel or a change to it.
