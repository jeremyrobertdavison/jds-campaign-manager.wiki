> **Documentation status:** Based on the v0.4.0 feature documentation on `main` and the published v0.4.1 release. Instructions have not been independently walked through in the installed application. JDCM is alpha software.

# Troubleshooting

| Problem | What to check |
| --- | --- |
| Windows warns about the installer | Verify the file came from official Releases. Do not disable security protection. |
| A campaign is missing | Check Active, Archived and Trash filters; clear search. |
| SRD records cannot be edited | Make a homebrew copy of a supported record. |
| An automatic backup did not run | Check the schedule, destination, storage permissions and whether the application was open. |
| A backup fails inspection | Keep the original file; do not restore a corrupt or untrusted archive. Try another verified backup. |
| A Foundry import does not behave as expected | Check the exact Foundry and D&D5e versions, inspect conversion warnings and verify the imported record manually. |
| Development changes appear missing | Verify which version you launched; installed and development builds use separate data directories. |

If the problem persists, report it through [GitHub Issues](https://github.com/jeremyrobertdavison/jds-campaign-manager/issues). Include the JDCM version, Windows version, steps to reproduce, expected behavior and actual behavior. Remove private campaign information, credentials and identifying details from logs or screenshots. Report security vulnerabilities according to the [security policy](https://github.com/jeremyrobertdavison/jds-campaign-manager/blob/main/SECURITY.md), not a public issue.
