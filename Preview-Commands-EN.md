# Preview Commands

Preview welcome, verify, and leave messages without anyone having to join or leave the server. All previews are ephemeral (visible only to you).

**Permission:** Manage Guild

| Command | Function |
|---|---|
| `/welcome preview` | Welcome message (banner / embed / text — depending on `mode` in `welcome.yml`) as if **you** had just joined |
| `/welcome preview-leave` | Random leave message with your name |
| `/welcome preview-verify` | Verify embed + button (without actually posting the panel) |
| `/welcome preview-captcha` | Example image CAPTCHA with the solution revealed |

---

## Example

```
/welcome preview
→ Bot renders the welcome banner with your avatar
→ ephemeral — only you can see it
```

Useful after making changes to banner colours, the verify embed, or leave messages in `configs/modules/welcome.yml`.
