
# Security Policy

## Reporting a Security Vulnerability

Security vulnerabilities should be reported responsibly.

Please do not disclose security vulnerabilities through public GitHub issues before the maintainer has had an opportunity to review them.

If GitHub Private Vulnerability Reporting is enabled for this repository, use it to submit a report privately.

If private reporting is unavailable, contact the repository maintainer through their GitHub profile and request a private reporting channel. Avoid sharing sensitive technical details publicly.

## What to Include

A security report should include:

- A clear description of the potential vulnerability.
- The affected component or feature.
- Steps to reproduce the issue, if safe to provide.
- The potential impact.
- Any suggested mitigation, if known.

## Scope

Security reports may concern:

- Code execution and process handling.
- Language-server communication.
- File and buffer handling.
- Dependency vulnerabilities.
- Unexpected access to local resources.
- Other security-related weaknesses in ide-core.

## Important Security Note

ide-core currently does not provide a security sandbox for executed code.

Do not assume that code executed through its runner is isolated from the host system. Only run code you trust in environments where you understand the associated risks.

## Response

The maintainer will review submitted reports and determine appropriate next steps.

There is no guaranteed response or resolution timeline.
