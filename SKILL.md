---
name: "gog-oauth-recovery"
description: "Recover gog Google Workspace OAuth after invalid_grant failures."
---

# gog OAuth Recovery

Use this when a workflow using `gog` fails with auth errors such as `invalid_grant`, expired token, revoked token, missing refresh token, or Google Drive auth failure.

## Configure Per Workspace

Set these values from the local workspace before running commands:

- `GOG_ACCOUNT`: Google account email to re-authorize.
- `GOG_SERVICES`: comma-separated services needed by the workflow, for example `docs,drive,sheets`.
- `VERIFY_DRIVE_PARENT_ID`: optional Google Drive folder ID used for read-only verification.
- `FAILED_WORKFLOW_DIR`: optional local directory for the workflow that failed.
- `FAILED_WORKFLOW_COMMAND`: optional command to rerun after auth is restored.

Do not commit personal emails, folder IDs, OAuth client secrets, refresh tokens, or local private paths into a public skill.

## Recovery Workflow

1. Confirm the failure is an OAuth/token failure.
   - Look for `invalid_grant`, `expired`, `revoked`, `refresh token`, `auth token`, or `unauthorized_client`.
   - Do not use this skill for ordinary file-not-found, permission, render, YAML, Chrome, or network failures.

2. Inspect current auth state.

   ```bash
   gog auth status
   gog auth list
   ```

3. Re-authorize the account using the existing stored OAuth client credentials.

   ```bash
   gog auth add "$GOG_ACCOUNT" --services "${GOG_SERVICES:-docs,drive,sheets}"
   ```

4. If `gog auth add` reports an existing broken token and does not overwrite it cleanly, remove only the broken token for the affected account, then add it again.

   ```bash
   gog auth remove "$GOG_ACCOUNT"
   gog auth add "$GOG_ACCOUNT" --services "${GOG_SERVICES:-docs,drive,sheets}"
   ```

   Only remove the token when re-adding failed or the token is clearly unusable. Do not remove client credentials unless the user explicitly asks.

5. Handle browser or consent prompts.
   - If a local browser opens and the account can be selected/approved without needing secrets from the user, proceed.
   - If Google asks for a password, 2FA, passkey approval, CAPTCHA, or account choice that cannot be completed safely, message the user with the exact prompt and wait.
   - Do not ask the user for a Google password or 2FA code. Let them complete the Google prompt directly.

6. Verify access with a small read-only command.

   If a Drive folder ID is configured:

   ```bash
   gog drive ls --parent "$VERIFY_DRIVE_PARENT_ID" --max 1 --json --no-input -a "$GOG_ACCOUNT"
   ```

   Otherwise:

   ```bash
   gog auth list
   ```

7. Rerun the originally failed workflow once, if configured.

   ```bash
   cd "$FAILED_WORKFLOW_DIR"
   eval "$FAILED_WORKFLOW_COMMAND"
   ```

8. Report the outcome briefly.
   - If auth is fixed and the workflow returns no changes, say auth is fixed and the rerun found no new work.
   - If files were processed, summarize the file names and actions.
   - If auth still fails, include the exact failing command and the compact error.

## Safety Rules

- Do not exfiltrate OAuth tokens, client secrets, refresh tokens, keychain entries, or credential files into chat.
- Do not delete broad Google credentials or unrelated account tokens.
- Do not use `--no-input` for the re-auth command; it must be allowed to open the OAuth browser flow.
- Use `--no-input` for verification and scripted workflow commands after auth is restored.
- Do not send emails, create calendar events, edit Drive contents, or upload files unless that was the original failed workflow or the user explicitly asks.

