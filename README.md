# Detection Coverage Ledger: agent skill

Detection Coverage Ledger is a Jira app (Atlassian Forge) that measures how well a team's detection rules cover
MITRE ATT&CK threat profiles. It exposes 10 tools through a Rovo MCP server.

This repository holds the open-source agent skill for it, not the app's source code.

- `skills/detection-coverage/SKILL.md`: teaches an MCP-capable agent the workflow (measure, find gaps, lint, register, record a test).
- `PRIVACY.md`: what the app stores and where.

## Use the skill

1. Install the app on a Jira Cloud site. A site admin then enables external MCP: Atlassian Administration, the site's
   Connected apps, Detection Coverage Ledger, View app details, Tools, Enable tools.
2. Connect your MCP client to `https://mcp.atlassian.com/forge/bb4eb950-be5a-4142-87f4-c883c5860848` and sign in.
3. Copy `skills/detection-coverage/` into your agent's skills folder.

Built by ATK with an AI coding agent. Questions: support@atkvn.com

## MITRE ATT&CK

The app includes data from MITRE ATT&CK. © 2026 The MITRE Corporation. This work is reproduced and distributed with the
permission of The MITRE Corporation. MITRE ATT&CK® and ATT&CK® are registered trademarks of The MITRE Corporation.
This project is not affiliated with or endorsed by MITRE.
