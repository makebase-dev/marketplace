# Defects to check before calling a screen done

Each of these shipped at least once and was caught by a review round.

## Layout

- [ ] A horizontally scrolling chip row inside a fixed-height flex column collapses to 0 px: give it `flex: none` and `padding-block` so focus rings are not clipped.
- [ ] Icon buttons shrink in crowded bars: `flex: none`.
- [ ] Titles truncated to an ellipsis next to many icon buttons: move secondary actions into a ⋯ menu, allow two lines.
- [ ] A centred floating pill with `dir="ltr"` plus an RTL `translateX(50%)` rule runs off screen.
- [ ] `aspect-ratio` children with percentage heights collapse: use `min-height` in `em`.
- [ ] A class name reused for two meanings (`.big` for a number and for a large screen) blows up type.
- [ ] Desktop frames with fixed widths make the review page itself overflow on phones.
- [ ] Content not capped (72 rem) on wide screens; empty halves on desktop.
- [ ] A table or list page capped narrow beside a side menu: work lists use the full width.
- [ ] A header row allowed to wrap: with a long name the fold chevron drops to its own line, on a different side per row.
- [ ] A sticky heading inside a scrolling list given the page's top-bar offset: a blank band above it.
- [ ] A map or canvas with a higher `z-index` than the bottom bar covers it, most visibly in dark mode.
- [ ] A tall photo header pushes the page's only button behind the bottom bar at 360 px.
- [ ] A table cell left out when its value is empty: the row's other values shift under the wrong headers.
- [ ] A long label overlapping the next column instead of ending in an ellipsis.
- [ ] Desktop tables reshaped for phones by `max-width` override blocks: write phone-first.
- [ ] The asset version not raised after a stylesheet or script change: installed phones keep the old files.

## Behaviour

- [ ] `popover="true"` instead of `popover="auto"`: the menu no longer closes on a tap outside, and the page behind does not dim.
- [ ] Listeners added again on every in-place save: a dropdown opens several stacked copies and looks stuck; a copy button copies several times.
- [ ] A row dragged over a folded group moves into its hidden list and disappears: open the group when the row reaches it, and outline the drop target.
- [ ] A save that reloads the page: scroll returns to the top and filters are lost.
- [ ] A count refreshed by re-ordering the whole list: the list jumps and the next tap hits another row.
- [ ] A toggle request ("flip") instead of a set request: sent twice, it undoes itself.
- [ ] A tab bar that shows a different number of tabs at different phone widths.
- [ ] A swipe that changes tab while the user is ticking rows.
- [ ] A wheel picker that needs a tap on the centred value before it counts.
- [ ] A page that states something as current when its data is missing ("this is what visitors see now" over yesterday's record).

## Semantics and accessibility

- [ ] Custom radio cards are `div role="radio"` without keyboard: use native inputs in a `fieldset`/`legend`.
- [ ] A radio-like toggle group is either native radios or toggle buttons, never `role="radio"` without arrow keys.
- [ ] Chips that open a menu carry `aria-haspopup`, not `aria-pressed`.
- [ ] Every screen has one `h1`; section labels are headings.
- [ ] Dialogs: `aria-modal`, focus moves in, Tab trapped, Esc closes, background `inert`, focus returns.
- [ ] Status messages (`role="status"`) for feedback; timers have `role="timer"` with a full-sentence name.
- [ ] Accessible name starts with the visible label; names localised.
- [ ] Decorative SVG `aria-hidden`; meaningful SVG `role="img"` + name.
- [ ] Disabled primary actions explain why ("Pick your section to start.").
- [ ] Nothing preselected where the default would send a minority user down the wrong path.

## Colour

- [ ] A selected/today marker drawn in the same colour as the fill under it (1:1).
- [ ] A fill colour used as text.
- [ ] Control edges on raised surfaces (sheets) below 3:1.
- [ ] Interactive chips in light mode styled with the card colour (invisible): outline them.
- [ ] Neighbouring progress levels differ by hue only.

## Content

- [ ] Counts without units; breakdowns that don't sum; the same item labelled differently on two screens; previews that ignore their own toggles.
- [ ] Docs, tokens and prototype disagree (sizes, breakpoints, labels): fix the docs in the same change.
- [ ] Two controls for one state (a bookmark and a "Later" button).
- [ ] "0 days" for a streak that has not started; a status with a count of 0 offered as a filter.
- [ ] A route, an id or a field name shown to the user.
- [ ] A day taken from UTC: evening records show the next day.
- [ ] "+99", a reversed currency mark or a trailing minus in right-to-left (`rtl-i18n.md`).
- [ ] "Small" text tokens that resolve to the body size.
