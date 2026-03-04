# OpenClaw Google Antigravity Auth (Custom)

Custom OpenClaw plugin for `google-antigravity` OAuth using **your own** Google OAuth client credentials.

## Why
The legacy `google-antigravity-auth` path was removed from upstream releases. This plugin keeps an opt-in, self-managed flow using your own `clientId` and `clientSecret`.

## Files
- `index.ts` - plugin implementation
- `openclaw.plugin.json` - plugin metadata + config schema

## Configure in `openclaw.json`

```json
{
  "plugins": {
    "load": {
      "paths": [
        "/root/.openclaw/workspace/plugins/google-antigravity-auth"
      ]
    },
    "entries": {
      "google-antigravity-auth": {
        "enabled": true,
        "config": {
          "clientId": "YOUR_CLIENT_ID",
          "clientSecret": "YOUR_CLIENT_SECRET"
        }
      }
    }
  }
}
```

## Security Notes
- Never commit real OAuth secrets to public repos.
- Use environment-specific secret injection for production.
- Rotate credentials immediately if leaked.

## Test
```bash
openclaw models auth login --provider google-antigravity
```
