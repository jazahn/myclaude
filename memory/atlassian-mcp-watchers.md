---
name: atlassian-mcp-watchers
description: The claude.ai Atlassian MCP cannot add another person as a Jira watcher (watchJiraIssue acts only on the caller); do it by hand or @mention
metadata:
  type: reference
---

The claude.ai Atlassian MCP connector's only watcher operation is
`watchJiraIssue`, which adds or removes **the calling user** and nothing
else; `discover` finds no operation that takes an accountId, and
`createJiraIssue` / `editJiraIssue` have no watchers field. There is no Jira
API token in `~/.claude/.credentials.env` either, so the REST
`POST /rest/api/3/issue/{key}/watchers` path is not available from a session.

**How to apply:** when asked to add someone as a watcher (hit 2026-11-25 on
AAIS-629 for Bruce Tikofsky, accountId `557058:df8ab661-331c-4086-bfe3-
3baa01e00b38`), say up front that the connector cannot do it and the user
must click the watchers icon in Jira. Do not substitute an @mention comment
unless asked: it notifies once but does not subscribe. Look up account ids
with `lookupJiraAccountId` (returns many loose matches; pick by email).

Related: [[jira-adf-task-lists]].
