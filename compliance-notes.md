# Accessibility Compliance Notes

## 1. Project

- Project: Project Spark, Week 1, Bingo (Bond Bingo, Body Bingo, Microbe Bingo)
- Files covered: bingo-bonds.html, bingo-anatomy.html, bingo-microbiology.html (same engine, markup, and colors; only words, intro art, and names differ)
- Date: December 19, 2026

## 2. WCAG version and level by criterion

Target: WCAG 2.2 AA, AAA where achievable.

| Criterion | Level achieved | Notes |
|-----------|----------------|-------|
| 1.1.1 Non-text content | A | No informative images. Legend swatches are aria-hidden; their meaning is also given as text on each square. |
| 1.3.1 Info and relationships | A | Landmarks (banner, main, contentinfo), heading order h1 > h2 > h3, tables with scope and captions, labels tied to inputs with for/id. |
| 1.3.2 Meaningful sequence | A | DOM order matches visual order. |
| 1.4.1 Use of color | A | Square states use text as well as color ("Your pick", "Marked", "Free") plus aria-pressed. |
| 1.4.3 / 1.4.6 Contrast | AAA for body text, clues, and squares; AA (large text) for oxblood-glow display text | See section 3. |
| 1.4.10 Reflow | AA | Tested at 414px wide; layout stacks to one column. |
| 1.4.11 Non-text contrast | AA | Navy borders 11:1. Gold pick border is 2.9:1, so the pick state is always also shown by the "Your pick" label and the pressed state. |
| 1.4.12 Text spacing | AA | No fixed-height text containers except board squares, which grow with the grid. |
| 2.1.1 Keyboard | A | Every control is a native button or input. Arrow keys, Home, and End move between board squares. |
| 2.1.2 No keyboard trap | A | Verified. |
| 2.3.3 Animation from interactions | AAA | prefers-reduced-motion removes card lift and transitions. |
| 2.4.1 Bypass blocks | A | Skip link to main content. |
| 2.4.3 Focus order | A | Focus moves to the new view's heading on every screen change, and to the answer or feedback after a reveal or lock-in. |
| 2.4.7 / 2.4.11 Focus visible / not obscured | AA | 3px navy outline with white halo on every focusable element. |
| 2.5.8 Target size (minimum) | AA | Buttons are at least 44px tall. Board squares are at least 56px. |
| 3.3.1 / 3.3.3 Error identification and suggestion | AA | Setup and join errors use role="alert", set aria-invalid, and move focus to the field. |
| 4.1.2 Name, role, value | A | Board squares have full accessible names (column, row, term, state); toggles use aria-pressed; the "calls so far" toggle uses aria-expanded. |
| 4.1.3 Status messages | AA | Polite aria-live region announces each call, lock-in, answer, and bingo. Feedback and verification results are live regions. |

## 3. Color contrast audit (dark game theme, rebuilt Dec 19, 2026)

| Text / background | Ratio | Result |
|-------------------|-------|--------|
| Light #F5F1E8 on page #141416 | 16.32:1 | Pass AAA |
| White on panel #202024 (definitions, headings) | 16.24:1 | Pass AAA |
| Soft #CFCFD3 on panel (body text) | 10.45:1 | Pass AAA |
| Muted #A9A9B0 on panel (labels) | 6.95:1 | Pass AA, AAA large |
| Gold #C9A14A on panel (eyebrows, call numbers) | 6.71:1 | Pass AA, AAA large |
| Champagne #D9BC82 on panel (answers) | 8.86:1 | Pass AAA |
| Oxblood glow #D0644F on page (title, large only) | 4.92:1 | Pass AA, AAA large |
| White on oxblood #8B3A2E (buttons, marked squares) | 7.66:1 | Pass AAA |
| Light on card square #2A2A2F | 12.67:1 | Pass AAA |
| Ink #141416 on gold buttons | 7.61:1 | Pass AAA |
| Square border #74747C on panel (non-text) | 3.5:1 | Pass 3:1 |

## 4. Keyboard navigation flow verified

Intro: Skip intro has focus on load. Title: sound and help buttons, difficulty and timer toggles (aria-pressed), Start solo, Open a class room, join fields and Join. Solo: card squares (arrow keys move inside the card), Not on my card, Next call (focused after each answer), Quit. Host: Start, Reveal, Next call, Show join code, End game. Team: card squares, Not on our card, Lock in, Call BINGO, Leave. Help and result dialogs take focus and return it; Escape closes help.

## 5. Screen reader testing

Automated checks of the accessibility tree in headless Chrome: accessible names on all board squares, live region updates on lock-in and reveal, landmark and heading structure. Not yet tested with a live screen reader. Recommended before wide release: VoiceOver on iOS Safari (team device mode) and NVDA on Chrome (projector mode).

## 6. Known limitations and remediation plan

- The 20-second solo timer and optional class timer are game mechanics. 2.2.1 (Timing adjustable) is met in class games with the "No timer" option; solo has no untimed option yet. Remediation: add an untimed solo setting.
- Sound effects play only after a user action and can be turned off with the sound button.
- Live class rooms need the Supabase Realtime connection (same project as Vital Strike); if it fails, the page says so.
- Live screen reader pass still pending (section 5).

## 7. Reviewer

Initial build and automated review: Claude, for Dr. Sharilyn Rennie. Human review pending.

## 8. Font and subject-version update (December 19, 2026)

- "Bingo" in titles and the column letters use Caveat (handwritten, weight 700). These are large display text (well over 24px) in light or oxblood-glow on charcoal, so the large-text thresholds in section 3 apply. The visible title is also the accessible name, so the handwritten style does not change what a screen reader announces.
- Taglines moved to Lora italic 400 in #CFCFD3 on charcoal (well above 7:1). Clue text dropped from weight 700 to 500, same white on panel color.
- Body Bingo and Microbe Bingo use the same markup and states as Bond Bingo. The intro art (heartbeat trace, microbe shapes) is decorative and aria-hidden, and its motion stops under prefers-reduced-motion.
- Each file has its own iframe id and storage prefix, so embeds and saved settings do not collide.
- Automated runs (headless Chrome) on all three files: solo game, three-team Battle with block and pull, verified bingo, Study the misses. No script errors.
