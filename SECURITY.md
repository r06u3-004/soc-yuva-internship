# Security Policy

## Scope

This repository contains documentation, templates and example detection logic for a
SOC internship. It does not contain production code, live credentials or a deployed
service.

## Reporting a security issue

If you find a security issue in this repository, do not open a public issue containing
sensitive details. Contact the repository owner through the GitHub profile:

<https://github.com/r06u3-004>

Include:

- A description of the issue.
- The affected file or section.
- Steps to reproduce, if applicable.
- The potential impact.
- Whether any sensitive data is exposed.

Do not include real credentials, personal data or exploit code in the report.

## Lab safety

The detection examples and test procedures are intended for an isolated, authorized
laboratory. Do not execute them against production systems, third-party systems or
networks you do not own or have explicit permission to test.

The scenarios use benign actions only. They must not be modified to perform destructive
activity, real credential theft or malware execution outside a controlled environment.

## Sensitive data

Do not commit:

- Passwords, API tokens, private keys or certificates.
- Personal data of employees, customers or victims.
- Confidential incident data.
- Malware samples or exploit code.
- Large packet captures or disk images.

If sensitive data is committed accidentally, remove it from the repository and rotate
the affected credential immediately. Deleting the file in a later commit is not
sufficient because Git history retains it.

## Example detection logic

The SPL queries and Suricata rules are examples. They are not warranted to be complete,
accurate or safe for production. Validate them against your environment before use.

## Supported versions

This is a documentation repository with no released software versions. The current
`main` branch is the supported version.
