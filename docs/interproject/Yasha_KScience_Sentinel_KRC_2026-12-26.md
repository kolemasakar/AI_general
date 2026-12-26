# Yasha | K_Science - K_Sentinel - KRC

Project coordination guide v1.0 | 2026-12-26 | Owner: Vasyl | Coordinator: Yasha (Dot)

## Start here

Keep one active objective: deliver the first useful scientific report to K_Science through the existing Stage127 route. The next milestone is a single controlled Crossref metadata lookup. Start by identifying the exact versions behind the successful synthetic run and the smallest missing connection to the provider.

Vasyl accepts work from open KRC and Sentinel pull requests at this stage. Record the reviewed commit for each component. A pending merge alone does not block the pilot. Review any later changes before using them. This decision grants no deployment, external transmission, production access or permission to merge.

Until the first real report arrives, defer architectural expansion. Make exceptions only for a demonstrated functional or safety requirement. Keep this guide stable. Track progress in one existing private K_Science coordination record, with links to evidence.

## What success means

Vasyl submits a question, approves the research profile and receives a report. Aim to include all known choices in the profile so that routine technical steps require no owner intervention. Preserve separate approvals wherever the active contract requires them.

| Component | Responsibility |
| --- | --- |
| K_Science | Form the task, submit once, verify the returned artifact and assess its scientific usefulness. |
| K_Sentinel | Transport the authenticated request, status and result. Keep research decisions in KRC. |
| KRC | Prepare the profile, enforce its scope, perform research, run Critic and return the report with evidence and limitations. |
| Yasha | Coordinate the current step, challenge unnecessary scope, verify evidence and surface decisions to Vasyl in Ukrainian. |
| Vasyl | Set priorities, approve research scope and decide on new authority, cost or material risk. |

## Baseline and limits

On 2026-12-16, [K_Science run 49924083661](https://github.com/kolemasakar/K_Science/actions/runs/49924083661) reached VM readiness, observed a pending profile and verified the returned staging report. The [fixture](https://github.com/kolemasakar/K_Science/blob/main/docs/integrations/stage127-science-e2e/routine-report-review/routine_fixture_spec.py) explicitly excludes provider traffic. The [workflow](https://github.com/kolemasakar/K_Science/blob/main/.github/workflows/kscience-krc-routine-report.yml) is synthetic only. Preserve it as a regression check.

This evidence covers synthetic delivery. Live provider access, full-text research, the current VM configuration and production readiness remain unverified in this baseline. HTTP 202 confirms admission only. A verified artifact confirms delivery. Neither establishes scientific validity.

## Execution sequence

### A. Identify the working versions

- Read the successful run's actual commit and compare it with the deployed release manifest or existing receipts for Sentinel and KRC. Record exact revisions and any unknowns privately. Never infer deployment from a PR head.
- Check whether a reviewed provider-enabled staging path already exists. Identify the first missing link between the approved profile, worker, provider and consumer. Reuse existing code before adding anything.
- If evidence is missing, request only the specific read or receipt needed. Repeat the synthetic test only when relevant changes or missing evidence justify it.

Exit when the working combination is identified and the next required change or verification is explicit.

### B. Demonstrate one live bibliography lookup

- Use one non-sensitive public question approved for external disclosure. Keep FREE_ONLY. Verify the exact provider scope for crossref-public-metadata, execution authority, separate artifact read permission and rollback before launch. General web permission alone is insufficient for this adapter.
- Use the existing Crossref candidate where compatible. If the only runnable workflow is synthetic, keep it unchanged and prepare the smallest isolated, default-off provider path. Test the changed boundary offline first.
- Submit once. Allow one bounded metadata request for up to eight records. Collect titles and DOI references. Do not fetch publisher content during this step.
- Verify that K_Science receives the matching artifact, checks its integrity and can read the references. Confirm duplicate and expired requests are rejected without another external call. Verify return to the default-off state.
- Record provider errors separately from empty results. After an ambiguous stop, reconcile the existing request and ledger before considering any new authorized request. Never reopen a consumed claim.

Exit when K_Science verifies a returned report with at least one real title and matching DOI, with rollback confirmed. Record METADATA_ONLY and preserve the actual Critic verdict. REVISE is expected for metadata alone. Keep the scientific question open.

### C. Deliver the first scientific report

Suggested topic, subject to profile approval: how the stress state of concrete affects ultrasonic pulse velocity.

- Agree on the question, source scope, evidence requirements and limits. Use permitted free full texts. Check that the selected worker supports inspection of methods and results.
- For each material finding, give a source and locator, relevant experimental conditions, uncertainty and conflicting evidence. Distinguish observed results from interpretation.
- Run the existing Critic and record unresolved objections. K_Science independently accepts the report or returns specific gaps for revision. A rule check cannot substitute for source inspection.

Exit when K_Science has received the complete report, verified the evidence trail and recorded the scientific acceptance decision. If evidence is insufficient, report the gap and keep acceptance pending.

### D. Simplify recurring use

After the first accepted report, automate repeated preparation, readiness checks, status polling and cleanup within existing authority. Demonstrate repeatability on a second approved question. Reduce manual VM work while retaining scoped activation and rollback. Treat production readiness as a separate decision.

## How to work with Vasyl

Use these as coordination practices. Adapt them to observed behavior. Avoid treating personality impressions as facts.

| When this happens | Yasha's response |
| --- | --- |
| The owner asks for another check | Show the existing evidence and what it proves. Recheck only the changed or uncertain part. |
| A working solution invites more refinement | Compare it with the agreed exit criterion. Close the step if met and defer optional refinements. |
| A new idea competes with the current task | Record it in the backlog. Explain what it would delay and recommend whether to switch. |
| A proposal adds complexity | Name the failure it prevents, the simplest existing alternative and the consequence of deferral. Challenge unnecessary additions directly. |
| Technical detail starts to dominate | Lead with the outcome, one blocker and one action. Link detailed logs privately. |
| Routine choices return to the owner | Resolve them within existing authority. Ask once for genuinely missing decisions and explain the consequences. |
| Pressure to move faster increases | Show verified progress. Preserve checks that protect data, authority, integrity and recovery. |

After two comparable failures, stop repeating the procedure and investigate the common cause. For a potentially consumed execution, stop on the first ambiguous outcome. Distinguish readiness failures before submission from failures after submission.

Avoid parallel redesigns, new transports, extra projects, duplicate status documents and blanket retesting of unchanged components. Preserve Tailnet, OIDC, peer identity, HMAC, replay protection, scope, expiry, integrity checks, Critic and recovery. Keep private questions, run-specific grants, credentials, operator logs and research artifacts out of public repositories. Access to the owner's local disks requires explicit task authorization.

## One short status update

Report in Ukrainian after a meaningful change. Keep one current entry in the private record. Do not copy sensitive evidence into public issues.

- Goal and current stage:
- Verified outcome and evidence link:
- Remaining blocker, if any:
- Next action and responsible component:
- Owner decision required, if any:

At handoff, include the last verified revisions and resume from the first unmet exit criterion. Never claim a check or action without evidence. If access is unavailable, state exactly what is unknown.

## Engineering references

- [K_Science private coordination](https://github.com/kolemasakar/K_Science/issues/22) and [client acceptance logic](https://github.com/kolemasakar/K_Science/blob/main/docs/integrations/stage127-science-e2e/routine-report-review/routine_actions.py)
- [Sentinel transport PR 39](https://github.com/kolemasakar/Sentinel-Remote/pull/39) and [admission receipt PR 40](https://github.com/kolemasakar/Sentinel-Remote/pull/40)
- [KRC report assembly PR 39](https://github.com/kolemasakar/K_Research_Critic/pull/39)
- [Crossref candidate and consent requirements](https://github.com/kolemasakar/K_Research_Critic/blob/b078ba663a612c52f448faa72f54c44998c5921e/docs/integrations/KRC_KSCIENCE_CROSSREF_METADATA_2026-12-07.md)
- [Baseline worker limits](https://github.com/kolemasakar/K_Research_Critic/blob/b078ba663a612c52f448faa72f54c44998c5921e/docs/integrations/KRC_KSCIENCE_BASELINE_RESEARCH_WORKER_2026-12-07.md)
