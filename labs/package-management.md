# Fedora Linux — Package Management and CLI Applications

**Academic lab | November 24, 2026**

## Objective

Install software using Fedora's package management tools, execute terminal applications, and interpret installation results.

## Environment

Fedora Linux, Bash, DNF and RPM packages.

## Observed results

| Application | Evidence and outcome |
| --- | --- |
| figlet | Installed with `sudo dnf install figlet`; executed `figlet "Hello Linux"` and produced ASCII text. |
| fortune | Successful installation transaction followed by repeated execution of `fortune`. |
| sl | Successful package installation and execution of the terminal train animation. |
| cowsay | Initial installation encountered an RPM transaction lock; subsequent command-not-found installation prompt completed successfully and displayed the requested text. |
| cmatrix | Terminal screenshot shows the running animation. |
| MapSCII | Terminal screenshot shows the interactive text-based map from the classroom Telnet exercise. |

## Troubleshooting observation

The cowsay installation initially failed because another RPM transaction was running. Running cowsay then produced a command-not-found message and offered to install the missing package. After accepting the prompt and allowing the queued installation to finish, the program displayed its expected output.

Package managers use transaction locks to prevent concurrent changes from interfering with package state. Avoid deleting locks or forcibly stopping package transactions without investigating the active process.

## Security relevance

Package management is a foundation for maintaining systems and applying security updates. Administrators should use trusted repositories, review installation prompts and verify transaction results. Telnet does not encrypt its traffic and should not be used for sensitive administrative sessions; SSH is preferable for remote administration.

## Evidence and limitations

This write-up is based on screenshots from the completed classroom exercise. The original images are retained privately; the observed results are summarized here. This is an introductory CLI and package-management lab, not a security-hardening exercise.
