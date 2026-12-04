---
name: detection-coverage
description: Measure and close detection coverage gaps against MITRE ATT&CK threat profiles, using the Detection Coverage Ledger MCP tools on an Atlassian Jira site. Use when the user asks what attacks their SOC can or cannot detect, wants to register or lint a Sigma/Wazuh/KQL/SPL rule, record a detection test, or turn coverage gaps into Jira work.
---

# Detection coverage workflow

You have the Detection Coverage Ledger tools (a Forge app's Rovo MCP server at
`https://mcp.atlassian.com/forge/bb4eb950-be5a-4142-87f4-c883c5860848`). Detections live in a Jira project as work items labelled
`detection` plus one `mitre-<TechniqueID>` label per technique. Test results live on each item.

## Answer "how covered are we?"

1. `list-threat-profiles` — pick the profile the user means. If none fits, offer `set-threat-profile`
   from the threat groups that target them (ATT&CK group IDs or names, e.g. `G0102` or `Wizard Spider`).
2. `get-coverage` with `projectKey` and `profile`. Report, in this order:
   - validated % (tested and passed within `staleDays`) — the number that matters;
   - any-detection % — includes untested, stale and failing rules;
   - failing detections (broken today), stale ones, then the heaviest gaps;
   - `hygiene` items: technique tags that are revoked or unknown. Offer the replacement ID.
3. Never round up or call a technique "covered" if its state is `untested`, `stale` or `failing`.

## Close a gap

1. `find-gaps` — heaviest first; note `openTickets` so you do not duplicate work.
2. Write the rule in the user's format. Tag it with the technique (Sigma: `attack.t1059.001`;
   Wazuh: `<mitre><id>T1059.001</id></mitre>`).
3. `lint-rule` until `ruleOk` is true. Explain each remaining warning instead of hiding it.
4. `register-detection` with the rule text. If it returns `relatedGapTickets`, tell the user those can be
   closed once the rule is tested.
5. After the user (or a lab) tests the rule, `record-validation` with `pass`/`fail` and concrete evidence:
   what was run, on which host, what alert appeared and how fast. No evidence, no "pass".

## Turn gaps into work

`create-gap-tickets` (max 10 per call) creates one Jira item per uncovered technique, skipping those that
already have an open gap ticket. Confirm the count with the user before calling it.

## Rules

- Tools act with the calling user's Jira permissions; if a call fails with 401/403, say so plainly.
- `seed-demo` is only for empty trial sites. Do not run it on a real project.
- ATT&CK data: © The MITRE Corporation, reproduced with permission. Do not claim full coverage of
  any tactic: ATT&CK does not enumerate every possible technique.
