# Reworking an app that is already in use

The phases in `SKILL.md` start from an idea. An app people use every morning cannot stop for a prototype: its rework ships in steps, each one live before the next. This is the path that took one admin app from "not good at all on mobile" to a phone-first app while its team kept using it daily.

## Before anything

- The daily job keeps working. Ask which job must never break (taking attendance tomorrow morning) and test it after every step.
- A design system comes first when the owner says spacing and colour are not consistent (`design-system` skill when installed). It does not fix the app by itself: one audit found over 95 % of values already came from tokens while the screens were still hard to use.
- Write down the audience's device and daily apps (`ui-craft` `familiar-patterns.md`).

## Steps

| # | Step | Output | Gate (owner decides) |
|---|---|---|---|
| 1 | Audit | The whole-app audit of `ui-audit` `work-screen-checks.md`: five areas, one report each, with the owner's screenshots passed to the right area | none |
| 2 | Proposal | One page: the verdict, a map from each current control to the familiar pattern that replaces it, the order of work, and the decisions that are the owner's (each with a recommendation and its consequence) | Answers to the decisions |
| 3 | Quick fixes | What is broken today: content covered by a bar, a button off screen, wrong text, reversed numbers. Half a day, shipped alone | Ship |
| 4 | Frame | Type steps, the top bar with title and back, the bottom bar with the same tabs at every width | See it, ship |
| 5 | Shared pieces | One list row, group header, bottom sheet, floating + button, snackbar with Undo, filter chip, picker family; each in the design catalog | See it, ship |
| 6 | Pages by use | The pages opened every day first, then the rest. Each page moves onto the shared pieces; nothing is restyled in place | See each, ship |
| 7 | Cleanup | Old components and unused rules deleted, stylesheet phone-first with a test that keeps it so, docs and design system updated | none |

## Rules

- Each step is its own pull request and ships on its own. Stack them only when one needs the other, and say the merge order.
- Show every step rendered at phone width, and locally signed in, before it goes live.
- When two parallel pieces of work build the same component (two filter chips), merge them into one before either ships.
- A design-system rule the rework contradicts is rewritten in the same change, with what replaced it.
- After the rework, every new request names the shared piece it uses, or says why it needs a new one.
- Keep a list of what could only be checked on a real phone (gestures, the installed app, the keyboard), and hand it to the owner with each step.

## What the owner will still ask for

Expect these after the rework, and build them from the shared pieces:

- A row that carries too much: move the rare facts behind an icon, the rare actions into ⋮.
- A header that takes too much height: search and calendar behind icons.
- Numbers that look like buttons: make them text.
- A list shown as chips: make it rows.
- A control that should behave like the one in the map, calendar or chat app they use.
