# UTIS Prototype (HTML/JS) — Netlify

Minimal static prototype (no build). One Netlify Function calls the LLM and returns plain text.

## Deploy (quick)
1. Put files in a git repo (index.html, styles.css, netlify.toml, netlify/functions/solve.js).
2. In Netlify site settings, set env var `OPENAI_API_KEY` to a valid key.
3. Connect repo to Netlify and deploy. No build needed; `netlify.toml` copies files to `dist`.

## Use
- Open the site, paste a problem, press “Solve It”.
- Output is plain text with sections (issue type, summary, root cause, steps, alternative, prevention, safety).

## Safety
- Function blocks obvious destructive commands and refuses harmful/illegal asks.
- Advisory only; for emergencies or legal matters, contact professionals/authorities.

