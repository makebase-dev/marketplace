# Component audit

Use when asked to audit components rather than pages, or after page-level audits stop finding much. Audit each component on its own, in every variant and state, then as it appears on each screen.

## For each component

| Question | Pass |
|---|---|
| Role | One sentence says what it is for; nothing on it serves a different job |
| Familiar pattern | It works like a control the audience already uses in the apps they open every day; name the app and the pattern. A home-made control where a common one exists is a finding |
| One of a kind | The app has one version of it. Two bottom sheets, button systems or filter styles are one finding that lists them |
| Hero | Exactly one element is visually dominant, and it is the thing the user came for (an item's own name, a single number), not an identifier or code |
| Tiers | At most three levels: quiet identity and state / hero / quiet context. Codes are not inside the hero |
| Information load | Every fact helps the decision made here; facts the user does not need here (identifiers repeated from the page, internal counts) move to a details view |
| Defaults vs exceptions | Default states are quiet; only exceptions get a filled badge or colour |
| Icon vs text | Icon + word by default; icon alone only for universal controls with an accessible name; no icon reused with two meanings; known icons reused where they help recognition |
| Target | One target per component (the whole card a link), not a card that looks clickable plus a button doing the same |
| Actions on a row | One main action; the rest in one ⋮ menu or sheet. The name keeps most of the width and stays on one line |
| Readout or control | A number the user only reads is text; only what can be tapped looks like a chip, pill or button |
| Group header | Cannot be mistaken for a row: its own band or card, with the group's count on the same line |
| States | Default, hover, focus, active/pressed, selected, disabled, loading, empty, error; selected and current not shown by colour alone. Seen with a slowed connection and a failed request, not read from the code |
| After repeated use | Works the same after five in-place saves: one copy opens, an outside tap closes it |
| Grouping | In lists, siblings separated by hairlines inside one container; group headings outside and above, a size step larger |
| Units and numbers | Every count has its unit; breakdowns add up to the total |
| RTL | Mirrors as `rtl-checks.md` says |

## Report

Use the `ux-audit.md` report format, one block per component, and name the laws (visual hierarchy, Von Restorff, recognition over recall, Occam's razor, proximity, common region). When the owner disagrees with a change ("worse"), propose a simpler version, not a more elaborate one. Simpler means quieter: never propose removing information or a function the owner uses without saying so.
