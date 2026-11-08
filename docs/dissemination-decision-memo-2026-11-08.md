# Dissemination decision memo — 2026-11-08

**Study:** joss-issue-121-external-validation  
**Review window:** 2026-07-26 through 2026-11-08 (105-day default decision point)  
**Decision:** CLOSE ACTIVE DISSEMINATION; PRESERVE NEGATIVE RESEARCH

## Formal decision

```text
DISSEMINATION COMPLETED
NO INDEPENDENT EXTERNAL EVIDENCE RECEIVED
RESEARCH REMAINS PRESERVED
NO DETECTOR DEVELOPMENT AUTHORIZED
```

“Dissemination completed” denotes closure of the bounded dissemination decision window, **not** proof that outreach messages were actually sent or that external engagement occurred.

## Evidence examined

- `results/public-interest/impact-log.json`: seven governed counts all zero; `entries: []`; last recorded `as_of_utc` is **2026-07-26**, not today's date.
- `results/public-interest/impact-log.csv`: one SUMMARY row, seven zeros, no evidence rows; agrees with JSON baseline.
- `PUBLIC-INTEREST.md`, `README.md`, `docs/archival-and-dissemination-status.md`: no validated independent outcomes reported.
- GitHub issue #6 and its available comments: archival activity and verification, not independent replication or downstream impact. Earlier record says public posts 0, invitations 0, follow-ups 0.
- Existing tag/Release/SWH archival verification and Zenodo manual-upload preparation are **preservation actions**, not qualifying external impact.

## Outcome adjudication

| Governed outcome | Verified count | Supporting external evidence |
|---|---:|---|
| Independent reproductions | 0 | None recorded |
| Independent human re-annotations | 0 | None recorded |
| External citations | 0 | None recorded |
| Protocol adoptions | 0 | None recorded |
| Accepted upstream corrections | 0 | None recorded |
| Measured user-benefit outcomes | 0 | None recorded |
| Documented productization decision changes | 0 | None recorded |

**Limit of inference:** The logs are stale (2026-07-26). No entry is recorded as of the review, and no qualifying evidence was found in the examined repository records; this is **not proof** that no independent activity occurred anywhere on the internet. Unverified or undiscovered external claims cannot be counted.

## Scientific and product decision

The frozen issue-121 out-of-sample result remains negative: accuracy 0.553 against the preregistered 0.750 gate; recall 0.292; three predicted hard findings disproved; zero observed README blockers in the locked dynamic validation. No new independent evidence justifies changing the scientific conclusion or productization decision.

**Do not** modify frozen evidence, tune detector v0.1 on issue-121 outcomes, build detector v0.2, or create a GitHub Action. Do not claim validated user benefit, adoption, citations, or external replication.

## Operational disposition

1. **Stop proactive outreach now.** Do not initiate new public posts, individual invitations, or unsolicited follow-ups under this dissemination campaign.
2. Leave the repository, independent-replication instructions, issues, and PR intake available for unsolicited future evidence.
3. A future credible submission can be evaluated separately under the existing evidence policy, with source, independence, raw evidence, conflicts, and reviewer decision recorded; it does not retroactively justify productization.
4. Archival metadata may be corrected when real DOI/record identifiers are verified, without touching frozen research data. Zenodo publication remains a separate archival task, not a condition for this decision.

## Audit references

- [Impact log JSON](https://github.com/kodlbegiko/research-readme-smoketest/blob/main/results/public-interest/impact-log.json)
- [Impact log CSV](https://github.com/kodlbegiko/research-readme-smoketest/blob/main/results/public-interest/impact-log.csv)
- [Public-interest policy](https://github.com/kodlbegiko/research-readme-smoketest/blob/main/PUBLIC-INTEREST.md)
- [Archival and dissemination status](https://github.com/kodlbegiko/research-readme-smoketest/blob/main/docs/archival-and-dissemination-status.md)
- [Archival verification issue #6](https://github.com/kodlbegiko/research-readme-smoketest/issues/6)
- [Frozen publication tag](https://github.com/kodlbegiko/research-readme-smoketest/releases/tag/research-closeout-issue-121)
