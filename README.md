# ux-polish-rules

A Claude Code plugin containing one skill, `ux-polish-rules`. It applies tiered UX feel-and-polish rules when building or reviewing UI:

- **Tier 1, hard rules:** feedback, errors, navigation state, accessibility, honesty. Always applied.
- **Tier 2, defaults:** timings, sizes, and spacing, defined once as tokens and tuned per product.
- **Tier 3, style:** premium looks, applied only on request.

## Install

```powershell
/plugin marketplace add C:\repos\ux-polish-rules-plugin
/plugin install ux-polish-rules@ux-polish-rules-marketplace
```

Then ask Claude to build or review a screen. The skill triggers on UI building and review work.

## Source

Distilled from 52 captions of the @motion_ui_interface posts. The numbers are the author's demonstration values, which is why they sit in Tier 2.
