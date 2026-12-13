# Review loops and taking feedback

## Blind audit rounds

The single most productive habit. Each round:

1. Spawn a **fresh** reviewer agent. Give it the files, the audience and the owner's goals, and tell it to run `ui-audit` (accessibility and UX). Do **not** give it earlier findings: an anchored reviewer confirms your view.
2. Ask for findings ranked by severity with where / observed / criterion / fix, plus what it could not check, under about 900 words.
3. Fix everything that holds up, verify in the browser (both themes, both directions, phone and desktop), commit.
4. Only then start the next round.

What rounds found, in order of discovery (expect the same shape):

| Round | Typical finds |
|---|---|
| 1-2 | Real WCAG failures: broken accessible names, invisible rows (0 px flex children), keyboard-unreachable custom controls, colour-only states, fixes that themselves introduced bugs |
| 3-4 | Consistency: the same thing named five ways, counts that don't add up, the same item with two labels, docs vs prototype drift, too much accent colour |
| 5-7 | Hierarchy and space: crowded bars, cards with no hero, empty desktop space, legibility of documents at real scale, mirroring of controls inside other-direction content |

Five to seven rounds before findings become minor. Then switch to a **component-level** pass (role, hierarchy, information load, icon vs text per component).

## Taking the owner's taste feedback

- When they say "not clear" or "worse", go **simpler**, not more clever: remove a tier, a legend, a decoration. The 22-dots summary was worse than a bar; the bar plus one line was right.
- Simpler means quieter, not less. Asked for "a better layout for the steps on each row", removing the steps brought back "but I want the steps we had, maybe in another style". Restyle or tuck behind an icon first; ask before removing information or a function the owner uses.
- When they point at a screenshot, fix the whole pattern (all three card types), not only the instance.
- A comment about a quality is about the system: "text hierarchy in the whole system, not just this page", dates "on all the system", undo "on every toast". Sweep every screen that has it, then write the rule in the design system in the same change.
- Read a screenshot for more than the one thing named: list what else in it breaks a rule, and say so.
- "Chaotic", "random", "weird" name a symptom. Find the cause before changing anything: which things look alike but differ, which pieces do not line up, what needed a paragraph to explain.
- When they approve a direction ("dark is much better"), record the rule and the numbers in the docs so it survives.
- Say what you will not do and why when a request conflicts with evidence (e.g. confetti), and offer the calmer alternative.

## Show before shipping

Owner's words, more than once: "I need to see it locally before we proceed", "show me", "I want to see a copy locally before we deploy".

- Every visible change is shown rendered before it is merged or deployed: a screenshot of before and after at phone width, or the local page open and signed in.
- A layout question is answered with a drawing of the options, not a description. Two options, each with its cost, and a recommendation.
- A taste choice (a card, a badge, a palette) gets two to four numbered variants side by side in one image the owner can forward to their team (`imagery.md`).
- Keep one local test account and record where its password is kept, so "log me in so I can try it" takes one step.
- Say what was not checked: gestures and installed-app behaviour need a real phone, so name them and hand the owner the preview.

## Verification habits

- Re-run a scripted DOM check after every change: broken attributes (`<` or `>` in any attribute), leaked template text (`${`, `undefined`, `NaN`), text contrast of every text node against its effective background, target sizes, `h1` per screen, overflow per scroll container, `<bdi>` count in RTL.
- Screenshot after view transitions finish, not during (cross-fades look like bugs).
- Check at 360 or 375, 820, 1280 (and 1920 for side-by-side reading) in dark/light × each language.
- Check with the real amount of data, a slowed connection, a forced failure, and the same action several times in a row (`states-and-feedback.md`).
- Check as a member with the fewest permissions as well as the owner.
