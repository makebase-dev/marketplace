# Work-screen checks

Run on every screen people work in on a phone: lists to tick, requests to process, records to look up, admin pages. An accessibility pass and a law-by-law UX pass both missed what made one live admin app "not good at all" on mobile: flat type, tall rows, daily actions far down the page, home-made controls. These checks measure it.

The fix for each finding is in the `ui-craft` skill's `references/work-screens.md`, `familiar-patterns.md` and `states-and-feedback.md`.

## Set up

- Phone first: 360 × 640, then 390 × 844. Desktop at 1280 and 1600 after that.
- Real amounts of data. Ask for a copy of real data, or seed the local database with as many rows as production has (300, not 12). Remove what you seeded.
- Sign in twice: as the owner, and as a member with the fewest permissions.
- Start from the first screen after sign-in, not from a deep link.

## Measure

Set `SEL` to the selector of the main list's rows, then run at scroll top:

```js
(()=>{const SEL='li,tr,[role=listitem]';const vh=innerHeight,vw=innerWidth,sz={};let n=0;
const w=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT);
while(w.nextNode()){const t=w.currentNode;if(!t.textContent.trim())continue;const el=t.parentElement,s=getComputedStyle(el);if(s.visibility==='hidden'||!el.getClientRects().length)continue;const k=Math.round(parseFloat(s.fontSize))+'px/'+s.fontWeight;sz[k]=(sz[k]||0)+1;n++}
const type=Object.entries(sz).sort((a,b)=>b[1]-a[1]).slice(0,6).map(([k,c])=>k+' '+Math.round(c/n*100)+'%');
const bars=[...document.querySelectorAll('body *')].filter(el=>['fixed','sticky'].includes(getComputedStyle(el).position)).map(el=>el.getBoundingClientRect()).filter(r=>r.height&&r.width>vw*.5&&r.bottom>0&&r.top<vh).reduce((a,r)=>a+Math.min(r.bottom,vh)-Math.max(r.top,0),0);
const rows=[...document.querySelectorAll(SEL)].filter(el=>el.getClientRects().length).map(el=>({r:el.getBoundingClientRect(),c:el.querySelectorAll('button,a[href],input,select,[role=button]').length}));
const h=rows.map(x=>Math.round(x.r.height)).sort((a,b)=>a-b);
return JSON.stringify({viewport:vw+'x'+vh,type,barsShare:Math.round(bars/vh*100)+'%',rows:rows.length,rowsOnFirstScreen:rows.filter(x=>x.r.top>=0&&x.r.bottom<=vh).length,firstRowTop:rows[0]?Math.round(rows[0].r.top):null,rowHeightMedian:h[h.length>>1]||0,rowHeightMax:h[h.length-1]||0,controlsPerRowMax:Math.max(0,...rows.map(x=>x.c)),pageScreens:+(document.documentElement.scrollHeight/vh).toFixed(1)})})()
```

| Field | Finding when | Severity |
|---|---|---|
| `type` | One size and weight holds more than about 60 % of the texts, or fewer than three sizes appear | Major |
| `barsShare` | Fixed and sticky bars take more than a third of the screen | Major |
| `rowsOnFirstScreen` | Fewer than 6 rows of the main list | Major; Critical when it is 0 or 1 |
| `rowHeightMedian` | A one-line row over 72 px | Major |
| `rowHeightMax` | Rows of very different heights in one list (names wrapping) | Minor |
| `controlsPerRowMax` | More than one main action and one ⋮ | Major |
| `pageScreens` | More than about 10 screens with no paging or "show more" | Major |

Then by hand:

- [ ] The action done every day is reachable without scrolling. Measure how far down it is in px.
- [ ] Every page has a title and a back control in a top bar.
- [ ] The bottom bar shows the same tabs at 360, 390 and 414 px.
- [ ] The bottom bar, the side menu, any tab strip and any swipe order list the same sections in the same order.
- [ ] Nothing covers the bottom bar (maps, sheets, sticky footers), in each theme.
- [ ] Count the taps for each daily job, and the pages one object is spread over.
- [ ] At 1280 and 1600 px: list and table pages use the width; no full-width buttons on wide rows; no column overlaps the next.

## Home-made controls

List every control with what it copies. A control with no familiar counterpart is a finding with the pattern to replace it (`ui-craft` `familiar-patterns.md`).

- [ ] No raw browser disclosure triangles, underlined text used as buttons, or `confirm()` and `alert()` boxes.
- [ ] One version of each control in the app: count the bottom sheets, button styles, row styles, filter styles and date formats. More than one of a kind is a Major finding that lists them.
- [ ] No help paragraph that explains a list's symbols.
- [ ] A number the user reads does not look like a chip or a button; chips are not used to list people or items.
- [ ] A count on a nav item does not overlap its label.

## Slow, failing and repeated actions

Local servers hide missing states. For each kind of action on the screen (a save, a filter, a navigation, a tick):

- [ ] Slow the connection (DevTools throttling, or a delay in the dev server): something shows within about 150-400 ms, the tapped control shows it is busy, and a second tap cannot double-send.
- [ ] Make the request fail (stop the server, block the URL): the message says why and offers Retry; nothing is shown as saved.
- [ ] Go offline: the app says so in its own language and look; what was entered is kept.
- [ ] After the action: scroll position, filters and search text are unchanged. Record `scrollY` before and after.
- [ ] Do the action five times in a row, then open each dropdown, menu and sheet once: one copy opens, and one tap outside closes it.
- [ ] Every overlay closes on a tap outside, on Escape and on the back gesture.
- [ ] A reversible action offers Undo; only an irreversible one asks first.
- [ ] Tap quickly down a long list: no jump, no missed or wrong row, and the count is right.
- [ ] Open the page in two tabs, act in one: the other does not keep a stale "not saved" state.
- [ ] Drag an item over a folded group and to the far end of a long list.
- [ ] Empty states: open each list with no data and with filters that match nothing.

Mark each one you could not do as "not checked". Gestures (two-finger turn, long-press, swipe) and the installed app need a real phone: list them under "Left to the user" with the preview address.

## Whole-app audit

When the owner says the whole app is hard to use, one pass over every page is too shallow. Split it by area, one fresh agent each, all reading only, each writing a report file:

1. Navigation and structure: bars, menus, depth, back, taps per daily job.
2. The pages used every day.
3. The public and rarely used pages.
4. Components: every control, with touch targets, contrast in each theme, direction, and the familiar pattern each should copy.
5. The design system: how much of it the app really uses, raw values, phone-first or not.

Pass every screenshot the owner sends to the agents whose area it shows. Combine the reports into one proposal: a verdict in five lines or fewer, the rule for the rework, an order of work where each step ships on its own (quick fixes, type and bars, shared components, pages by use, cleanup), and the decisions that are the owner's.
