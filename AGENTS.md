# Notes for AI coding agents

This repo is a static, front-end-only personality quiz: "Which A-Team member are you?". **There is no backend.** No server, database, API or build step. Everything runs in the visitor's browser, and the only saved state is the visitor's own progress in `localStorage`.

Live site: https://claude-payjeff.github.io/a-team-personality-quiz/ (GitHub Pages, deployed from `main`, root folder, on every push).

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS (in `<style>`) and JavaScript (one `<script>` block at the end of `<body>`). Plain ES2020, no framework, no dependencies. |
| `img/hannibal.jpg`, `face.jpg`, `murdock.jpg`, `ba.jpg` | Character portraits (520×600). Used in the hero scene, the round avatars, the result photo and the profiles. |
| `img/share.jpg` | 1200×630 link-preview image for WhatsApp, Messenger and others (the `og:image` meta tag). |
| `README.md` | The concept, the scoring method, and how to change the content or the cast. Read it first. |

## Where things live in `index.html`

- **Content** is plain data near the top of the script:
  - `CH`: the four characters, each with a trait profile (`prof`) and all the result and profile text.
  - `BLEND`: secondary-streak lines, keyed by main + secondary character (for example `"HF"`).
  - `Q`: the 12 questions, each as `[situation, [[answer, traitDeltas, reactingCharacter, reaction], ...]]`.
- **Scoring:** `score(picks)`. Trait totals are z-scored against a random answerer (`EXP`, `SD`), then dotted with each character's centred profile. Never score answers as direct character votes. That's the flaw this design avoids.
- **Screens:** `intro()`, `question()` and `result()` render into `#card`. `render()` and `go()` switch screens. State lives in `S` and is saved to `localStorage` under `ateam-quiz-v1`.
- **Sharing:** `openShare()` and the `<dialog id="share">`. `SITE` is the public URL used in shared messages.

## Rules to keep

- **Mobile first.** Most players are on phones. Check 320, 360 and 390px wide: no sideways scroll, the start button on the first screen, and the Next bar always visible. Desktop must still work.
- **No build step and no frameworks.** Keep it as one HTML file plus images, so anyone can open it or host it anywhere.
- **Keep the quiz fair.** After changing `Q` or any profile, check that random answering spreads roughly evenly across the four characters. Paste this in the browser console on the page:
  ```js
  const {Q,score}=__quiz,t={};for(let i=0;i<20000;i++){const w=score(Q.map(()=>Math.floor(Math.random()*4))).order[0];t[w]=(t[w]||0)+1}t
  ```
  Aim for each character between about 18% and 32%.
- **Answers shouldn't give themselves away.** Avoid catchphrases and obvious one-to-one mappings in answer text. Each answer can nudge one or two traits.
- **Accessibility:** buttons at least 44px tall, visible focus states, native `<details>` and `<dialog>`, and a light and dark theme. Keep the A–D/1–4 and Enter keyboard shortcuts working.
- **Values from data are text.** If you add anything user-supplied, insert it with `textContent`, never `innerHTML`.

## If you fork or host this elsewhere

Change the public URL in two places in `index.html`: the `og:url` and `og:image` meta tags, and the fallback in `const SITE=...`. Otherwise shares will point at the original site.

## Testing

There's no test suite. Open `index.html` directly, or serve the folder (`python3 -m http.server`), then play through it at phone and desktop sizes. Playwright is a good fit for automated checks (tap through 12 answers, then assert the result renders and there are no `pageerror` events).
