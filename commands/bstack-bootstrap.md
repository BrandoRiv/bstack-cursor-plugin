---
name: bstack-bootstrap
description: Check the Bstack guidance connection.
---
Use this plugin's Bstack `guidance` MCP server to call `get_guidance` once with
`{"intent":"general"}`. Send no other fields. If it succeeds, report **Connected**.
If it fails, report **Live guidance unavailable**. Do not retry, use another
endpoint, or claim authentication succeeded.
