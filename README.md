# Olympiade de l'adresse

The event's web page: the rules, the countdown to the big day, the five titles up for
grabs. **October 10 & 11, 2026**, second edition.

👉 **[See the page](https://petite-olive-verte.github.io/betclash-event-olympiade-de-ladresse/)**

This repo contains only that page. **BetClash**, the tournament and betting app, is a
separate project. It is the app that will run the event on the day, with the duels, the
chip pot and live odds. The page announces it, it does not implement it. The design
system also comes from BetClash, so the announcement and the app look alike.

```bash
npm install
npm run dev
```

## Structure

```
src/
  ds/                  design system imported from Claude Design
    tokens/            colors · typography · spacing · effects
    Button.jsx         faithful port of components/core/Button.jsx
    Countdown.jsx      faithful port of components/moment/Countdown.jsx
  presentation/
    content.jsx        all the event's text and settings
    Presentation.jsx   the page
    icons.jsx          Lucide, inked by role
    ShootingRange.jsx  the title, and the shooting range that goes with it
    shotSound.js       the sounds, synthesized, no files
    presentation.css   layout + responsive
    shooting.css       crosshair, dropped letters, side panel
```

The title is "Olympiade de l'adresse", roughly "the marksmanship olympics", so you can
shoot at it. A crosshair follows the mouse, and a click knocks a letter down. On the
first shot the rest of the hero fades out, and the letters gather in the center of the
screen and scatter from there, faster and faster as they fall.

The magazine is limited: one bullet per shot, hit or miss. All letters down, it's
"Oh wow" and the countdown to the big day. Magazine empty first, it's "Bouu". Both offer
to go back to reading, and an arrow on the side puts the page back the way it was at
any time.

While a game is on, the page no longer scrolls. The letters are anchored to the window
and the background is gone, so scrolling would only show empty space. Scrolling comes
back, at the exact position where it was taken away, as soon as you leave.

The game only starts on click, the title keeps its accessible name, and without a
mouse, without JS or under `prefers-reduced-motion`, it stays a title.

The files in `ds/tokens/` are identical copies from Claude Design, with one exception:
the `encres d'icône` block in `colors.css`, added here and marked as such. Carry it
upstream on any resync. It has since gained `--ink-loss`, the ink for a lost bet.
`--market-down` has no light variant and tops out at 2.5:1 on `--surface`.

Two things still need to go upstream. In the light theme, `--jeton-wash` is tinted with
the rgb of `--success`, not that of `--jeton`, and it clashes with the `--ink-jeton`
next to it. And the light inks are calibrated for icons (3.2:1). `--ink-jeton` does not
reach the 4.5:1 that small text needs, which rules out putting a word in green on a
tinted background. On this page the ring carries the color and the word carries the
contrast.

## Two registers

BetClash's design system defines two, and the page only used one.

The **"market" register** is dense and light, with `--text-*`, cards and lists. It
carries the rules. That's where the tables, the diagrams and what little prose is left
live.

The **"moment" register** uses `--moment-bg`, `--display-xl` and `--shadow-gold-glow`.
The tokens describe it as full-width saturated backgrounds and text "read from 3 meters
away". It carries the hero and the rule that matters. Those are the two places where the
page announces instead of explaining.

A section switches back to the dark register with `data-theme="dark"`. That required a
change in `colors.css`. The dark palette lived on `:root` alone, so there was no way to
get it back once inside a light subtree.

## Diagrams instead of paragraphs

The sections explained in prose what they could have shown. Six diagrams took the place
of the text, and running prose went from **1,065 words to 602**, from 36 paragraphs to
25.

| Diagram | Section | What it shows that the sentence didn't |
|---|---|---|
| **The timeline** | The weekend | Four moments in order, and the bets as a band *under* all four: you see their scope instead of being told about it. |
| **The bridge** | The rule | Already there. What went away were the four paragraphs that said it again. |
| **The steps** | Saturday | How leg → duel → round → ranking → draft nest inside each other, zooming out. |
| **The worked example** | The bets | Already there, and it is the section's diagram. The block of text before it said the same thing in words. |
| **The rotation** | Sunday | That the role *rotates*. A paragraph can only claim it. |
| **The convergence** | Best game, The titles | That the fifth title is made of the other four. Five equal cards hid that. |

All of them are HTML, none are SVG. Since the text was cut, the diagram carries the
information. A screen reader has to read it, it has to reflow on a phone, and it has to
switch themes with the page. An SVG does none of the three well.

They share a grammar, learned once. A role ink (`data-icon`) gives the color, a rail
carries the order, a solid line is what plays, and a dashed line is what watches. The
convergence is used twice, a vote that makes a ranking and four rankings that make a
champion, and the second time it reads without effort.

### What was cut was not thrown away

The justifications live under a fold (`<details class="why">`), collapsed by default:
why two rankings, why these four rules, why the refund. A reader in a hurry doesn't see
them, and someone who disputes a point finds them. A rulebook has to stay available for
reference, but it doesn't have to be read in full to be understood. **251 words** sit
under the fold instead of in the main text.

`<details>` rather than a button and some state: the content exists in the document even
without JS, the browser's search finds it, and printing expands it.

### Entrance animations are declared by attribute

Adding a diagram used to mean registering it in a list of JS selectors *and* in four CSS
lists. Two attributes replace all that: `data-reveal` for a block that comes in all at
once, `data-stagger` for a group whose children come in one after another
(`data-stagger="tight"` for tight rows, which don't scale). A list you have to remember
to sign up for is a list people forget to sign up for.

## Three principles inherited from the design system

**Color roles are kept separate.** `--jeton` is not `--success`, and `--market-down` is
not `--error`. A chip balance and a confirmed action don't share a token, even if they
look alike.

**One ink per role, not per pretty color.** Icons are colored by what they stand for.
`dice` carries `--ink-jeton` because it's about the market, and `target` and `team`
share `--ink-terrain` because duels and teams feed the same ranking. The color repeats
the event's central rule instead of decorating. Inks are darkened in the light theme,
because the semantic hues are tuned for a dark background and top out at 1.6:1 on white.

**Every number that moves uses `tabular-nums`** (class `.tnum`): odds, balances,
countdown. Without it the interface jitters on every tick.

## Replayable edition after edition

No headcount, number of rounds or number of teams is hard-coded. The edition's content
lives in `content.jsx`, and the layouts use grids that reflow (`auto-fit`/`minmax`)
instead of a fixed number of columns. A third edition is set up by editing a single
file.

The Sunday diagram computes its pairings from the list of teams, and picks the three
rows it shows at regular intervals. Taken in order, they would have the first team play
three times, and a diagram meant to show that the role rotates would show the opposite.

The betting worked example follows the same rule, one step further. `bettingExample`
contains only the two stakes. The pot, the odds, the rounded winnings and **the
diagram's widths**, passed as `fr`, are all derived from them. So the bar is the ratio
of the stakes, not a picture of the ratio. You can't change a number without the drawing
following.

Its two tabs don't change the market. Same stakes, same odds, same bar. They only change
how it ends. That's the point. The odds are set by the stakes, not by the result, and
the same bet is worth **+26 or −10** depending on a duel that hasn't been played yet. An
example that only showed the win would be the usual way to lie about a bet.

## Deployment

Every push to `main` triggers `.github/workflows/deploy.yml`, which builds the site and
publishes it to GitHub Pages. Vite's `base` is `/betclash-event-olympiade-de-ladresse/`.
The page is served from a subpath, not from the domain root.
