# Work screens on a phone

For apps people work in every day: lists to tick, requests to process, records to look up. `hierarchy.md` covers the card and the group; this covers the screen around them. Each rule comes from a phone audit of a live admin app whose owner called it "not good at all" on mobile.

## Budget the first screen

Measure at 360 × 640 before calling a screen done.

| Measure | Target | What failed |
|---|---|---|
| Rows of the main list visible without scrolling | 6 or more | One name visible under a date field, a search field and a filter row |
| Share of the first screen taken by bars and controls | A third at most | "Two rows taking half of the screen with the attendance taking the other half" |
| Height of a one-line row | 56-72 px | 89-197 px rows showed four people per screen |
| Page length | A few screens; page or "show more" at about 20 items | A list of 339 requests was 67,000 px long |
| Distance to the daily action | On the first screen | A copy button 3,500 px down; "Save" under a calendar |

To get there:

- Search and the calendar open from an icon in the top bar. Neither is a full-width field that is always open.
- A status line that only repeats what a chip or heading says is removed ("4 on the map · 32 without a place").
- A line appears only when it carries news: "showing 22 of 46 · clear filters" while a search narrows the list, not while one chip is on.
- The strip of days scrolls away with the page; only the count and the filter stay sticky.

## The row

- One line for the name at regular or medium weight, one grey line under it, one target for the whole row.
- One main action on the row (the tick, the accept button). Everything else goes in one ⋮ that opens a sheet. An action used for a few rows a day does not earn a place on every row.
- Names never wrap because of controls: count the controls first. Four controls leave the name half the width.
- A fact the user reads once (when a request was sent) goes behind a small icon with the value on tap and on hover.
- Numbers at the end of rows line up in a column.
- A list of people is rows, never a cloud of rounded chips: chips of different widths read as "random and not organized".
- A group header must not look like a row: its own card or tinted band, the group's number, name, time and count on one line.

## Readouts, chips and filters

- A number the user reads is plain text ("12 of 44 present", the number bold). A control the user taps is a chip or a button. A count drawn as a pill beside two filter pills "feels weird" because three things that look the same do different jobs.
- A count on a navigation item sits at the end of the row as text in a side menu, and as a small pill on the icon in a bottom bar. Write "99+" so the plus stays after the number in right-to-left.
- Chips are for filters and choices only.
- One filter pattern in the whole app. A chip shows its name, or its choice when one is set, and is filled while it narrows the list. Its sheet lists each option with its count and leaves out options with 0. A filter that only applies after another is chosen (sort order inside one group) lives in that filter's sheet.
- After an action, filters and search stay as they were.

## Type steps

- At least three steps that are really different on a phone: page title, row title, detail line. Check the computed sizes: a "small" token that resolves to the body size makes every row equally loud.
- Body and names 16 px or more. The grey detail line (dates, counts, hints) may be 14 px at regular weight with 4.5:1 contrast, in Arabic too. Nothing a task depends on goes below 14 px.
- A heading font that draws small letters needs a larger size: compare the heading with the names under it on screen, not in the token file.
- Bold belongs to one thing per row. A bold label beside a bold name competes with it.

## Navigation

- A top bar on every page: back, the page's own title, one or two icons. A pill that names the app is not a title.
- The same tabs in the bottom bar at every phone width. Four tabs and "More", chosen by what is opened most days. When labels do not fit, move the least used tab into "More".
- "More" is a grouped list, with daily work above rare pages.
- One list of sections. The bottom bar, the side menu, the tab strip and any swipe order show the same sections in the same order.
- A swipe does one thing in the app: act on a row, or change tab. Never both.
- Everything about one thing on one page with sections, not spread over four pages.
- A popover or menu closes on a tap outside, on Escape and on the back gesture.

## Desktop

- A page built around a table or a list uses the whole width beside the side menu.
- From about 1024 px a card becomes one line: name and details, then the date, then a normal-width button and ⋮. A full-width button on a wide row is a phone layout left behind.
- A side list beside a map gets enough width for its longest name; its row actions are icons with a tooltip and an accessible name.
- Write the stylesheet phone-first: base rules for the phone, `min-width` queries for more. A test that fails on a `max-width` rule keeps it that way.

## Dates, times and names

- One date format and one time format for the whole app, written in the design system. Day, month, year where the market writes it that way.
- Time as hours and minutes in the 12-hour or 24-hour form the users speak. Seconds on hover or long-press.
- The day comes from the users' time zone, never from UTC: an evening record must not show the next day.
- Never show a route, an id or a field name. An activity log reads as a sentence: who did what to whom, then the time.
- Search ignores what users cannot be expected to type the same way twice: spaces inside names, letter variants, word order, a pasted country code.
