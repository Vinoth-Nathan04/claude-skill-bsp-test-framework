# SDefender BSP Test Framework

This project deploys the PetaLinux BSP validator to SDefender over SCP, runs it
over SSH, retrieves the generated reports, and optionally publishes them to
GitHub and creates ClickUp tasks for failed cases.

## Run from a terminal

Interactive mode prompts for the board IP and SSH username:

```bash
./copy_bsp_validator.py --interactive
```

Or pass them as arguments:

```bash
./copy_bsp_validator.py --ip 192.168.1.115 --username root
```

The helper only copies when the target IP belongs to a subnet assigned to the
host. It copies the validator to `/tmp`, makes it executable, runs it with DOCX
generation disabled, and retrieves the reports into `reports/<run-id>/`.
Reports remain on SDefender under `/tmp/validation_reports/<run-id>/` too.

For automated execution from an agent, configure SSH key authentication. Do
not put an SSH password in command-line arguments. Password-based SSH requires
running the helper from a real terminal so OpenSSH can prompt securely.

## Claude Code skill

Use the `sdefender-bsp-validation` skill in `.claude/skills/` to run the
deployment and validation workflow.

## GitHub and ClickUp credentials

Configure `.cloud/.env` locally. The file is ignored by Git and has owner-only
permissions. Never share its token values in chat.

- Set `GITHUB_TOKEN` and `GITHUB_REPOSITORY` (`owner/repo`) to upload each JSON,
  HTML, and log report under `GITHUB_REPORT_PATH` on `GITHUB_BRANCH`. The token
  needs repository contents write permission. Before starting validation, the
  helper verifies the repository and creates it as private if it does not exist;
  the token must also be allowed to create private repositories under that
  owner.
- Set `CLICKUP_API_TOKEN` and `CLICKUP_LIST_ID` to create one task for each
  failed validation case. The token must have access to create tasks in that
  list.

An integration is skipped only when neither its token nor destination is
configured. If a destination is set but its token is missing, or an API call
fails, the helper reports the error and exits nonzero. Validation reports are
still retained locally.

If GitHub publishing fails after ClickUp tasks were created, fix the GitHub
configuration and retry only the saved reports to avoid duplicate ClickUp
tasks:

```bash
./publish_github_report.py reports/<run-id>
```
