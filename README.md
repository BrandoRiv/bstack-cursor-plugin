# Bstack Guidance for Cursor

A small, read-only connector to hosted Bstack guidance for an authorized Bstack
account. The plugin can be distributed publicly; installing it does not grant
access to Bstack. The hosted service currently has no public signup.

## Install and connect

Install **Bstack Guidance for Cursor** from the public Cursor Marketplace once
it is listed. Remove or disable any old Bstack pilot locally first so two
copies do not load. Authenticate from Cursor when prompted. The Bstack consent
screen should limit access to reading guidance. Use `/bstack-bootstrap` to check.

The connector's guidance request sends one predefined task category to
`https://bstack.tools/mcp/guidance`; it does not send prompt text, file content,
workspace paths, or credentials as tool arguments. OAuth authenticates the
connection separately. Hosted guidance may then be visible to your Cursor
client. No private preferences, runbooks, secrets, executables, or hooks are
bundled. If unauthorized or unavailable, the plugin continues without guidance.

Use at work only if your organization allows the plugin, external endpoint, and
account. This plugin does not bypass organizational controls.

## Updates

Use Cursor's built-in plugin update flow. `/bstack-update` compares the installed
version to the official listing when both can be verified. Changes to hosted
guidance do not require a plugin update.
