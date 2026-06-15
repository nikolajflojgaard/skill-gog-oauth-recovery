# gog OAuth Recovery

Recover `gog` Google Workspace OAuth failures without pretending browser login walls do not exist.

This AgentSkill is for workflows that use `gog` or a similar Google Workspace CLI and occasionally fail because a refresh token expired, was revoked, or started returning `invalid_grant`.

It gives the agent a safe recovery path:

1. confirm the failure is really OAuth-related
2. inspect current auth state
3. start the re-authorization flow
4. let the user complete Google browser/passkey/2FA prompts when required
5. verify read-only access
6. rerun the failed workflow once
7. report the outcome clearly

## What problem does this solve?

Scheduled Google Drive, Docs, or Sheets workflows often fail for boring reasons:

- expired refresh token
- revoked token
- stale local auth state
- `invalid_grant`
- account consent needs to be refreshed

An agent should not stop at "Google auth failed" if it can safely start recovery.

But it also should not overpromise. Google may still require a human to approve a browser login, passkey, 2FA prompt, CAPTCHA, or account selection. This skill makes that boundary explicit.

## When to use it

Use this skill when a `gog` workflow fails with errors like:

- `invalid_grant`
- `expired token`
- `revoked token`
- `missing refresh token`
- `unauthorized_client`
- Google Drive auth failure
- auth token cannot be refreshed

Do not use it for unrelated workflow failures:

- file not found
- YAML/rendering errors
- PDF generation errors
- Chrome/browser rendering failures
- ordinary Drive permission errors unrelated to OAuth
- network timeouts without auth evidence

## Installation

Copy `SKILL.md` into your agent skills directory.

Example:

```bash
mkdir -p ~/.config/agent/skills/gog-oauth-recovery
cp SKILL.md ~/.config/agent/skills/gog-oauth-recovery/SKILL.md
```

Adapt the path to your runtime.

## Workspace configuration

Set workspace-specific values outside the public skill.

Example:

```bash
export GOG_ACCOUNT="you@example.com"
export GOG_SERVICES="docs,drive,sheets"
export VERIFY_DRIVE_PARENT_ID="optional-drive-folder-id"
export FAILED_WORKFLOW_DIR="/path/to/workflow"
export FAILED_WORKFLOW_COMMAND="python3 scripts/sync_drive_specs.py"
```

Do not hard-code personal email addresses, private Drive folder IDs, OAuth secrets, refresh tokens, or local private paths into a public repo.

## Recovery workflow

### 1. Confirm the failure

Check that the error is actually about auth:

```text
invalid_grant
expired
revoked
refresh token
auth token
unauthorized_client
```

If the failure is not auth-related, debug the real failure instead.

### 2. Inspect auth state

```bash
gog auth status
gog auth list
```

### 3. Re-authorize

```bash
gog auth add "$GOG_ACCOUNT" --services "${GOG_SERVICES:-docs,drive,sheets}"
```

If the broken token blocks a clean re-add, remove only that account token and add it again:

```bash
gog auth remove "$GOG_ACCOUNT"
gog auth add "$GOG_ACCOUNT" --services "${GOG_SERVICES:-docs,drive,sheets}"
```

Do not delete broader Google credentials or unrelated accounts.

### 4. Handle browser prompts directly

If the browser flow opens and the user must approve Google login, passkey, 2FA, CAPTCHA, or account selection, ask them to complete that prompt directly.

Do not ask for their password or 2FA code in chat.

The agent can hold the callback listener open and verify afterward. It cannot safely bypass Google identity checks.

### 5. Verify read-only access

If a Drive folder ID is configured:

```bash
gog drive ls --parent "$VERIFY_DRIVE_PARENT_ID" --max 1 --json --no-input -a "$GOG_ACCOUNT"
```

Otherwise:

```bash
gog auth list
```

### 6. Rerun the failed workflow once

```bash
cd "$FAILED_WORKFLOW_DIR"
eval "$FAILED_WORKFLOW_COMMAND"
```

Rerun once so you know whether auth recovery fixed the original job. If it fails again, report the exact command and compact error instead of looping forever.

## Example report

Successful recovery:

```text
Google Drive auth is back. I re-authorized the account, verified read-only Drive access, and reran the failed workflow. Result: no_changes.
```

Human approval needed:

```text
I started the Google OAuth recovery flow, but Google is asking for browser approval/passkey/2FA. Please complete that directly in the browser. I will verify Drive access afterward.
```

Still failing:

```text
OAuth recovery did not complete. Verification still fails with invalid_grant on `gog drive ls ...`. The token may still be revoked or the browser consent flow did not finish.
```

## Safety notes

- Never print OAuth tokens, refresh tokens, client secrets, passwords, keychain dumps, or credential files.
- Do not remove unrelated Google accounts or broad credential stores.
- Do not use `--no-input` for the re-auth command because the browser flow may need to open.
- Use `--no-input` for verification and scripted follow-up commands.
- Do not edit Drive files or send Google Workspace messages unless that was the original failed workflow or the user explicitly asked.

## Repository contents

- `SKILL.md` - the actual reusable skill
- `README.md` - public documentation
- `LICENSE` - license terms

## Why this exists

OAuth failures are routine operational mess.

A useful agent should recover what it safely can, hand off clearly when Google needs a human, and then verify the original workflow instead of declaring victory too early.
