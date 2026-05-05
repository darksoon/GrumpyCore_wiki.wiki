# Preview Commands

Vorschau von Welcome-/Verify-/Leave-Nachrichten ohne dass jemand joinen oder leaven muss. Alle Previews sind ephemeral (nur für dich sichtbar).

**Berechtigung:** Server verwalten

| Command | Funktion |
|---|---|
| `/welcome preview` | Welcome-Nachricht (Banner / Embed / Text — je nach `mode` in `welcome.yml`) als wäre **du** gerade gejoined |
| `/welcome preview-leave` | Zufällige Leave-Nachricht mit deinem Namen |
| `/welcome preview-verify` | Verify-Embed + Button (ohne dass das Panel gepostet wird) |
| `/welcome preview-captcha` | Beispiel-Image-CAPTCHA mit aufgedeckter Lösung |

---

## Beispiel

```
/welcome preview
→ Bot rendert das Welcome-Banner mit deinem Avatar
→ ephemeral — nur du siehst es
```

Praktisch nach Änderungen an Banner-Farben, Verify-Embed oder Leave-Nachrichten in `configs/modules/welcome.yml`.
