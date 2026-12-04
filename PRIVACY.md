# Privacy: Detection Coverage Ledger

Last updated: 4 December 2026. Published by ATK. Contact: support@atkvn.com

The app runs entirely on Atlassian Forge. It makes no calls to servers outside Atlassian, and ATK runs no server for it.

**What it reads.** Work items in the Jira project you point it at: summary, labels, description and the app's own test results.
By default it reads and writes with the permissions of the person using it.

**What it stores in your Jira site.** Detections, gap tickets, labels and comments you ask it to create. When someone records a
test, the app saves the result, the time, the evidence text and that person's Atlassian account ID on the work item.

**What it stores in Forge storage, hosted by Atlassian.** Threat profiles: their names, descriptions and ATT&CK technique lists.
For each project, the result of the last gap-ticket request (issue keys and technique names), to avoid creating tickets twice.

**What ATK can see.** Technical logs and usage metrics that Atlassian shows to app developers, unless your admin turns that
access off. The app logs errors only: the tool name, the HTTP status and the error text, which can include a project or issue key.
ATK does not sell this information or use it for advertising.

**AI agents.** If you use the app through Rovo or another MCP client, that product handles your prompts and the tool results
under its own terms. The app itself makes no AI model calls.

**Removing data.** Uninstall the app to stop all access. Work items, labels, comments and saved test results stay in your Jira
site until you delete them. Atlassian deletes Forge storage under its own retention rules.
