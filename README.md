# Which A-Team member are you?

A personality quiz that matches you to Hannibal, Face, B.A. or Murdock.
It's `index.html` plus four portraits in `img/`. Keep them together, then open `index.html` in a browser or put the folder on any static host (GitHub Pages, Netlify, Cloudflare Pages, or any web server). It needs no build step, no server and no tracking. Only the Google Fonts load from outside.

## The concept

Most "which character are you" quizzes give each answer to one character and count votes. That has three problems:

1. **The answers give themselves away.** People spot "the Raphael answer" and pick the character they want.
2. **The result is one-dimensional.** You get a name and a paragraph, with nothing about *how* you got there.
3. **The scoring is flat.** Ten votes and a tie-break, so many people get the same lukewarm result.

This quiz measures **traits** instead of characters.

### Five traits

| Trait | What it measures |
|---|---|
| Strategy | planning, taking command |
| Charm | reading and persuading people |
| Grit | practical, direct, physical |
| Imagination | unconventional, playful, creative |
| Nerve | appetite for risk |

Each character has a 0–10 profile on all five, based on their personality in the show:

| | Strategy | Charm | Grit | Imagination | Nerve |
|---|---|---|---|---|---|
| Hannibal (the strategist) | 10 | 6 | 4 | 5 | 9 |
| Face (the fixer) | 5 | 10 | 2 | 4 | 5 |
| B.A. (mechanic and muscle) | 4 | 3 | 9 | 2 | 6 |
| Murdock (the wildcard) | 3 | 6 | 3 | 10 | 8 |

### Questions nudge traits, not characters

Each answer adds small amounts to one or two traits, for example `{charm:2, nerve:1}`. An answer can lean towards several characters at once. Tricking someone into a dentist visit with a fictional llama is Imagination *and* Nerve, so it pulls towards Murdock and a little towards Hannibal. Answer order is shuffled on every run.

### Scoring

1. Add up your five trait totals.
2. Compare each total with what a **random answerer** would score (the expected value and spread, worked out from the questions). Without this, a trait that turns up in lots of answers, like Nerve, would swamp the rest. Our first version put 90% of random answerers in Hannibal.
3. Score each character by the dot product of your adjusted traits with that character's *distinctive* traits (their profile minus the team average).
4. The top score is your match, and second place is your "streak". There are 12 hand-written blend lines, one for each pairing, e.g. "B.A. with a Hannibal streak".

We simulated 20,000 random runs and the results come out roughly even (about 20 / 23 / 29 / 27%). Answering consistently in one style reliably gives that character.

### Results

- Main match, with a "what your answers say about you" paragraph
- Secondary streak line
- A wry joke
- Your five-trait shape plotted against the character's profile
- Strengths and blind spots
- Percentage match for all four characters
- A "Copy my result" button for sharing

### Other touches

- After every answer, a team member reacts with a one-liner (48 in total), so it feels like the team is watching you.
- **Character profiles** (core drive, how they operate, behaviour under pressure, blind spot and a Big Five style sketch) open from the result: under "You and the team", each character's match bar opens their full profile.
- **Illustrated portraits** (`img/hannibal.jpg`, `face.jpg`, `murdock.jpg`, `ba.jpg`) are flat-colour poster-style illustrations, one per character. They're reused three ways: as file photos pinned in a row in the hero scene, as round face crops in the reaction bubbles (`FY` in the script sets where each face sits), and as the photo on the result and the profile cards. To use other art, replace the four files with the same names. Portrait-shaped images work best.
- Military dossier styling (olive drab, manila folder, stencil type, red stamp) and a black van with a red stripe, mid-jump.
- **Built for phones first.** On a phone, the scene and title shrink once the quiz starts, so the question and all four answers fit on screen. Back and Next sit in a bar pinned to the bottom, within thumb reach. Tapping an answer brings the reaction into view and gives a tiny vibration where the phone supports it. Tested at 320, 360 and 390px wide.
- **Page structure.** Each screen has one job: briefing, then quiz, then result. Anything secondary opens on demand in tap-to-open sections: "Who's on the team?" on the briefing, and the team comparison and "How this works" on the result. The result puts the most important things first: who you are and your match percentage, then the joke, what it says about you, your traits and your strengths. The comparison and the method come last. On phones, Retake and Copy result sit in a bar pinned to the bottom of the screen, like Back and Next during the quiz.
- **Progress is saved** on the device, so a reload or a closed tab picks up where you left off.
- **Sharing:** "Share result" opens a panel with WhatsApp (the full message, via `wa.me`), Messenger, Copy message, and the phone's own share menu where there is one. Messenger can only share a link, not text: on phones it opens the Messenger app with the quiz link and copies your result so you can paste it in, and on computers it copies the message and opens messenger.com. Link-preview tags and `img/share.jpg` make the link show as a card.
- **Keyboard:** A–D or 1–4 picks an answer and Enter moves on (a hint shows on desktop). Dark mode is supported.

## Working on it with AI agents

`AGENTS.md` explains the code layout and the rules to keep (mobile first, no build step, fair scoring) for Codex, Cursor, Claude Code and similar tools. `CLAUDE.md` points Claude Code to the same file.

## Changing it

All the content is in plain arrays at the top of the `<script>`:

- `CH`: characters, profiles and result text
- `BLEND`: secondary-streak lines (key = main + secondary, e.g. `"HF"`)
- `Q`: questions, each as `[situation, [[answer, traits, reacting character, reaction], ...]]`

To swap in another cast (turtles, Ghostbusters, a Scooby gang), keep the five traits or pick your own, give each character a profile, and rewrite the text. The scoring adapts automatically.

To check balance after editing, open the browser console and run:

```js
const {Q,score}=__quiz,t={};
for(let i=0;i<20000;i++){const w=score(Q.map(()=>Math.floor(Math.random()*4))).order[0];t[w]=(t[w]||0)+1}
t
```

A fair quiz gives each character roughly 25%. If one dominates, tone down that character's most extreme profile numbers.

---
Unofficial fan project, just for fun. The characters belong to their respective owners.
