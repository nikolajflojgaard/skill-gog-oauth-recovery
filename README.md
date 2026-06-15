# gog OAuth Recovery Skill

Public-safe AgentSkill for recovering `gog` Google Workspace OAuth failures such as `invalid_grant`, expired refresh tokens, or revoked tokens.

This repo intentionally uses environment placeholders instead of personal account names, Drive folder IDs, OAuth secrets, or private local paths.

## Use

Install or copy `SKILL.md` into your agent skills directory.

Configure local values such as:

```bash
export GOG_ACCOUNT="you@example.com"
export GOG_SERVICES="docs,drive,sheets"
export VERIFY_DRIVE_PARENT_ID="optional-drive-folder-id"
```

## Safety

Never publish OAuth client secrets, refresh tokens, passwords, keychain dumps, or private Drive IDs unless you intentionally want them public.

