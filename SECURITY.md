# Security Policy

If you've found a security problem in smoke-code, please report it privately through GitHub, not in a public issue. This page explains how to report one, which versions get fixes, and what to expect. Its last section describes what this project promises, so you can tell whether what you've found is a vulnerability or an ordinary bug.

## Reporting a vulnerability

Report it through GitHub's private vulnerability reporting: on this repository's **Security** tab, choose **Report a vulnerability**. The report is private, seen only by you and the people who manage this repository's security, and no email is needed. Please don't open a public issue, discussion, or pull request about it.

Include, if you can:

- an input or a set of steps that shows the problem, as small as possible, with anything personal removed;
- which version you used, and your language version and operating system;
- what happened, and what you expected to happen.

## Supported versions

Security fixes are made in the newest release only. While the version is `0.x`, a fix is published as a new release, and older versions aren't patched. If your project keeps a copy of this one ("vendoring"), update your copy to the fixed release.

| Version | Supported |
|---------|-----------|
| Newest release | Yes |
| Anything older | No |

No version has been published yet.

## What happens next

This project has a single maintainer, so there are no guaranteed response times, but security reports come first. You can expect an acknowledgement on the report, a fix in a new release once the problem is confirmed, and a published GitHub security advisory once the fixed release is out, crediting you unless you'd rather not be named. Please keep the problem private until the advisory is published.

## What this project promises

> **Fill this in for the repository**, then delete this note: what the project protects against, stated as promises a reporter can test, such as "runs no code from its input", "reaches nothing outside the files it's given", or "stops within fixed limits". Say which inputs are untrusted and who might write them. Then list, under the heading below, what breaks a promise, and what is only an ordinary bug.

### What counts as a vulnerability

Anything that breaks one of the promises above. Anything else that doesn't work as documented is an ordinary bug: please report it in a public issue with the bug report form.
