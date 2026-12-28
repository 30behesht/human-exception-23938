# HUMAN//EXCEPTION — The Last Human on Payroll

A bilingual, browser-only narrative mystery for Pollinations quest #23938.

**Premise:** An AI hired you to investigate the one thing it cannot understand: itself.

## Play
Open `index.html` through a static web host or local HTTP server. The game has five connected case files, inspectable evidence, consequential choices, three independent player metrics, and multiple endings. English is the default language; Persian is available from the language switch.

## Pollinations integration
The app uses the official `polli-connect` element from `@pollinations/ui` and sends optional narrative-response requests to the Pollinations Chat Completions API. The user authorizes a scoped key with a maximum $0.05 budget and one-day expiry. The key is kept by the official widget in session storage; this app does not copy it to localStorage or log it. The model allowlist is restricted to `openai/gpt-6-luna` and `openai/gpt-5.4-nano`. The app does not use a developer secret or a separate backend.

The game remains playable in local story mode without connecting an account. When connected, the current case summary and selected action are sent to Pollinations for a short in-character response. The story state and outcomes are determined locally, not by the model.

## Privacy and cost
- No analytics, tracking pixels, or external application backend.
- Game progress and language preference are stored locally in this browser.
- Evidence is revealed only when the player opens each record.
- Pollinations requests happen only after the player submits a decision and has connected.
- User key scope is limited to the two text models and usage permission.
- The spending cap is $0.05 per authorization; Pollinations may charge according to actual token use.
- Disconnect at any time using the official Pollinations widget.

## Development
No build step is required. Serve this directory with any static HTTP server, for example:

```powershell
python -m http.server 8080
```

Then visit http://localhost:8080.

## Project files
- `index.html` — bilingual application structure and Pollinations connection widget
- `styles.css` — responsive visual system, desktop/mobile layouts, RTL support
- `app.js` — narrative engine, evidence, branching decisions, local persistence, and Pollinations requests

## Quest
https://github.com/pollinations/pollinations/issues/23938

This repository is a new, standalone entry created for quest #23938.
