# AGENTS.md

Repository conventions for AI coding agents and human contributors.

## Retro filing

When running as the `retro` agent, invoke the `retro-filing-policy` skill
before writing output. It is loaded by the derived retro harness and is the
enforcement layer; this pointer is only reinforcement. Scores 0–3 are
summary-only, while scores 4–5 remain subject to the upstream duplicate and
recently-closed checks before filing.

## Website content conventions

Resource entries in `website/content/resources/_index.md` that link to
a video must embed the player inline using the `{{< rawhtml >}}`
shortcode with an `<iframe>` when the hosting platform exposes an
embed URL (for example, YouTube `/embed/` or Google Drive `/preview`).
Entries that link to articles or to media with no embeddable player
may omit the embed.
