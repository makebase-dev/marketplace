# Familiar patterns before new ones

Owner's rule, after a phone audit of an admin app: "the elements are not user friendly; take inspiration from popular apps that users are used to instead of inventing new stuff." And about a hand-drawn glyph: "go get an icon, why create everything from scratch?"

Users spend their day in a few apps. A control that works like one of those needs no learning; a home-made one needs a paragraph of help text above it.

## Steps

1. Name the apps this audience uses every day and the platform most of them hold (for an Arabic-speaking volunteer team on Android: WhatsApp, Gmail, Google Contacts, Maps, Keep, Tasks, and Material 3). Write the list in the design system.
2. For every new or reworked component, write the pattern it copies and from which app, before drawing it. Copy the behaviour as well as the look: what a tap does, what a long-press does, where the result appears.
3. With no familiar pattern for the job, say so, show the two closest ones, and ask the owner before inventing.
4. Take assets the same way: an icon from the product's icon set, a map control laid out like the map app users know, a date picker shaped like the phone's. Draw from scratch only when nothing exists.

## Pattern map

| Job | Copy | Behaviour to keep |
|---|---|---|
| A list of people or items | The chat or contacts row | Leading avatar or initial, name, one grey detail line, status at the end; tap opens |
| Acting on several rows | Long-press multi-select | A top bar replaces the title with a count and the actions; no checkboxes shown before that |
| Ticking through a list | A checklist app | Tap anywhere on the row ticks it; a sticky count stays on screen |
| Secondary actions on a row | The ⋮ menu or a bottom sheet | One ⋮ per row; the sheet opens with the row's name as its title |
| Moving an item to another group | "Move to…" in the ⋮ menu | A list of targets; drag is kept for fine ordering only, in a reorder mode |
| Adding an item | A floating + button | Bottom corner at the end side, above the bottom bar |
| Filters | Search on top, one row of chips | A chip opens a sheet of choices; an active chip is filled and shows its choice |
| A page inside a section | The platform's top bar | Back, the page title, at most two icons, then ⋮ |
| Sections of an app | A bottom bar | The same tabs at every phone width; the rest in a grouped "More" list |
| A result of an action | A snackbar with Undo | At the bottom, about 8 s, one at a time |
| Folding a group | A settings-style section header | The whole header is the target; a chevron at the end |
| A map | The map app's controls | Zoom, compass and location stacked at the bottom end; two fingers turn; a compass tap returns north; search flies to the result |
| Picking a time or date | The phone's wheel and calendar | The wheel commits the value in the centre without a tap; today is ringed, the chosen day filled |

## Home-made tells

Replace each of these with its pattern from the table:

- The browser's raw `details` triangle, or underlined text used as a button.
- The browser's `confirm()` and `alert()` boxes.
- Two or more versions of the same control in one app (four bottom sheets, two button systems, three WhatsApp buttons).
- A paragraph above a list that explains its symbols.
- Loose glyphs (×, ⇅, ⠿) as a row's controls, each with its own shape.
- Always-visible checkboxes and a bulk form above a list.
- A number badge or step circle only this app uses.

## One family of pickers

When the owner wants pickers that match the theme, build one family, not one per field:

- The dropdown, the time picker and the date picker share one sheet: the field's name at the top, the current choice marked with ✓, rows a thumb can hit, a tap outside closes without change.
- A bottom sheet below 600 px, a panel under the field above it.
- Keyboard: arrows move, Enter chooses, Escape closes; the field still accepts typed input.
- A choice applies at once when the field has one value. A wheel never waits for a second tap.
- When one value follows from another (an end time a fixed gap after the start), set it when the first is picked and offer the usual gaps as chips.
- Lists of 12 or more get a search box; grouped lists keep their headings.

Without that request, use the native control.
