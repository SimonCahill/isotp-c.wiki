# Reporting bugs

Before filing a report, check the [existing issues](https://github.com/SimonCahill/isotp-c/issues) and try the latest release or current `master` branch when practical.

## What to include

- isotp-c version, tag, or commit
- Target platform, compiler, compiler version, and build system
- Every non-default CMake option, Make variable, or `ISO_TP_*` definition
- Whether assertions are enabled
- A minimal reproducer or a small patch adding a failing test
- CAN identifiers, directions, timestamps, data lengths, and payload bytes
- Actual behavior and expected behavior
- Relevant debug output and link status/result values

Remove confidential vehicle data, credentials, and proprietary payloads before posting a public trace.

```text
isotp-c version/commit:
Platform and compiler:
Build configuration:

Steps to reproduce:
1.
2.
3.

Expected result:
Actual result:

CAN trace / minimal source:
```

## Security vulnerabilities

Do not report suspected vulnerabilities publicly. Use [GitHub Private Vulnerability Reporting](https://github.com/SimonCahill/isotp-c/security/advisories/new) and follow the repository's [security policy](https://github.com/SimonCahill/isotp-c/blob/master/SECURITY.md).

For non-security defects, [create a public issue](https://github.com/SimonCahill/isotp-c/issues/new).
