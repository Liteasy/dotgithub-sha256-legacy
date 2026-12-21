# Security policy

## Reporting a vulnerability

Please report security vulnerabilities **privately**. Do not open a public issue,
discussion or pull request containing exploit details.

Use GitHub private vulnerability reporting in the repository that contains the affected
code: **Security → Report a vulnerability**. For the open-source client this is
[`Liteasy/liteasy-app`](https://github.com/Liteasy/liteasy-app/security/advisories/new).
For cloud services, use the same channel and we will route the report internally.

Please include the affected product and version, your operating system, a description of
the impact, reproduction steps or a proof of concept, and any suggested mitigation. Tell
us if you would like to be credited.

We aim to acknowledge reports within **3 working days** and to agree on a disclosure
timeline with you. Please allow us a reasonable opportunity to ship a fix before public
disclosure.

## Scope

- **In scope:** source code in Liteasy repositories, release artifacts, the desktop local
  host, the Android app, the Connector browser extension and the Review MCP server;
  credential or user-data leaks; vulnerabilities triggerable by untrusted content such as
  a malicious paper or web page.
- **Out of scope:** findings requiring physical access to an unlocked device or a
  compromised operating system/browser; automated scanner reports without demonstrated
  impact.

## Supported versions

Fixes are prepared for the latest released version of each product. Older releases
receive fixes only when directly affected.

## Handling secrets

Never commit API keys, tokens, cookies, signing certificates or personal library data.
If you accidentally commit a credential, rotate it immediately and notify the maintainers
so history can be cleaned up.
