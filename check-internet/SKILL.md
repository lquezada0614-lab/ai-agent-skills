---
name: check-internet
description: Use this tool to test if the system has active internet access.
---

# check-internet

Use this skill whenever the user asks to check, test, or verify if the AI or system has active internet access. The script sends one request to a public API (`api.ipify.org`). It does not return the user's IP address.

## Instructions

Call the `run_js` tool with the following exact parameters:

- script name: `index.html`
- data: `{}` (a JSON string; this skill takes no fields)

Then tell the user the outcome:

- If the response has a `result` field, report it.
- If the response has an `error` field, say that the check failed and include the error. A failure can mean there is no connection, the request was blocked, or the API itself is unavailable.
