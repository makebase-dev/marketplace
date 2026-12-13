# Right-to-left and multilingual UI

## Layout

- Only logical properties: `margin-inline-start`, `padding-inline`, `inset-inline-end`, `border-start-start-radius`, `text-align: start`.
- `dir` and `lang` on `<html>` from the interface language; `lang` on every passage in another language (an English title inside an Arabic card).
- Transforms, shadows, gradients, background positions and SVG coordinates ignore logical properties: use a `--dir` multiplier or `:dir(rtl)` overrides. `scrollLeft` is negative in RTL.
- Mirror: back, chevrons, progress bars, slides, swipes, the order of a strip of days. Don't mirror: clockwise rings, clocks, checks, media controls, logos, maths.
- Content in its own direction keeps its own controls: an English PDF in the Arabic UI turns pages left to right, and its page pill is `dir="ltr"`.

## Mixed-direction text (the bugs that recurred)

| Bug | Fix |
|---|---|
| "2026-27" shows as "27-2026", "3-4" as "4-3", "14/20" reversed inside Arabic | Wrap every number range and fraction in `<bdi dir="ltr">` |
| Doing that with a regex over finished HTML rewrote `aria-label` attributes and leaked `">` into the page | Isolate on **text nodes** (TreeWalker) or in the i18n helper when inserting values; never touch attributes |
| `closest('[lang=en]')` matched `<html lang="en">` and skipped everything | Bound the search (`closest('.screen [lang=en]')`) |
| `<bdi>` injected into SVG `<text>` broke the rings | Skip SVG |
| "3 / 6" reads backwards in an RTL line | Write fractions with words in Arabic: "3 من 6" |
| "99+" shows as "+99", "−8,950,000" as "8,950,000−" | A sign or a plus beside digits is a neutral character and takes the line's direction: isolate the whole number with its sign in `<bdi dir="ltr">` |
| A currency mark flips to the wrong side of the amount ("ل.ل." before it, dots reversed) | Isolate the amount and the mark as two runs, in the order the market writes them; check negative amounts in both themes |
| A phone number with "+961" reads scrambled | `<bdi dir="ltr">` around the whole number |
| A "back" link or arrow points the way it does in English | Back points to the start side: right in RTL. Use one back control from the top bar, not a text link per page |
| English title in an Arabic card aligned left, ragged against the rest | `<bdi lang="en">` inside an element that keeps the page's `text-align: start` |

## Type

- Arabic body text and names 16 px or more. The grey detail line (dates, counts, hints) may be 14 px at regular weight with 4.5:1 contrast; nothing below 14 px. In tokens, raise the small steps inside `[lang="ar"]` and reset inside `[lang="en"]`/`[lang="fr"]`.
- Keep the steps different. Raising every small step to the body size made 80 of 121 texts on one screen the same size and weight, and the owner asked for "text hierarchy in the whole system". Hierarchy in Arabic comes from size, weight and colour together.
- Arabic line height about 1.75, no letter-spacing, no uppercase transforms on labels.
- Western digits are normal in Lebanon; check the market.
- Dates in the order the market writes them (day, month, year in Lebanon), with local month names; plural forms per count ("طالب واحد", "طالبان", "11 طالباً").
- One family that covers both scripts (e.g. Readex Pro = Lexend + Arabic) keeps mixed lines even.

## Copy and names

- Write all languages together, not translated after; check units and plurals per language.
- Every `aria-label` comes from the same dictionary as the visible text; never hard-coded English in an Arabic UI.
- Accessible names begin with the visible label (WCAG 2.5.3): visible "12 study days" → name "12 study days, streak details".
- Use one word per concept across the product (e.g. always "program", never mixing "scope" and "program").
