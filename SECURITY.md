# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems. Report them privately through [GitHub security advisories](https://github.com/AnastasiaZervas/ergohub-mcp/security/advisories/new) with:

- the affected tool or transport (stdio or Streamable HTTP)
- steps to reproduce, or a proof of concept
- the impact you expect

You will get an answer within seven days. Please allow time for a fix before disclosing the issue.

## Supported versions

Only the latest commit on `main` receives security fixes.

## Scope

The server acts with the permissions of the ErgoHub account whose token it receives; the ErgoHub backend enforces every permission. Reports about a tool exposing data or actions beyond what that account may reach, or about the HTTP transport leaking credentials, are in scope.
