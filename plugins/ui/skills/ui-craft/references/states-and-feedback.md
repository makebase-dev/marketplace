# States and feedback

Owner's words: "I don't see any loading states. We need to handle empty states, loading states, every state, error state as well." And: "every time I change the status it sends me to the top of the page."

A local server answers in 20 ms, so a missing state never shows while building. Slow the connection and force a failure before calling a screen done.

## Every action

| Moment | Show |
|---|---|
| Tap | The control reacts within 100 ms |
| Waiting over 150 ms | A thin progress bar at the top of the page for navigation, filters and search. For a save: a ring on the button that was tapped, and its row dimmed and inert |
| Done | A snackbar at the bottom that says what was saved, with Undo when the action can be reversed |
| Failed | A snackbar that says why, in the users' language, with Retry: no connection (nothing was sent), the site failed, no answer came back |
| Nothing to show | A line that says so, and why: the list is empty, or the filters hide everything, with "clear filters" |
| Wrong address, site error, offline | A page in the app's language and look, with a way back. The offline page is cached on the device |

- One mechanism for the whole app: one bar, one ring, one snackbar. A screen with its own status text keeps it only when it says more.
- A bar or spinner that appears for a fast answer flickers: wait 150 ms before showing it.

## An action never moves the user

- Save in place. The page keeps its scroll position, its filters and its search text.
- A row that leaves the list (it became done) goes, and the rows below move up. Nothing else moves.
- The result shows at the bottom, never as a banner at the top that pushes the page down.
- Update only what changed. Re-inserting every row of a long list to refresh one count makes the list jump, and the next tap lands on the wrong row.
- A dependent line clears with its source: when a bus is cleared, the stop shown under it clears without a reload.

## Fast repeated taps (ticking a list)

- The tick shows at once, with a small "not saved yet" mark.
- Ticks are kept on the device and sent together: about 2 s after the last tap, when the app goes to the background, when the connection returns.
- Send the value ("present"), never a flip. A request sent twice then changes nothing.
- No submit button: people tap a few names and close the app.
- Offline, say how many are waiting, and send them when the connection returns.
- Two open copies of the page share the waiting list: the copy that saves leaves the answer where the other copy reads it, or the other keeps "not saved yet" for good.

## Undo before confirm

- Every confirmation of a reversible action carries Undo. The snackbar stays about 8 s.
- Ask "are you sure?" only before what cannot be put back: a delete that loses history, signing out everywhere, a message already sent.
- Say which actions have no Undo and why (a password change, an invite link already shown, a merge of two records).
- Only the person who made the change can undo it, and not after someone else changed the same thing; say so when it is refused.

## Code that runs again

In-place saves re-run page scripts. Each run must not add a second copy of a listener:

- A dropdown that opened six stacked copies after five saves looked "stuck": each outside tap closed one copy.
- Attach delegated listeners once per page load, and test a control after several saves, not only on a fresh page.

## Speed is part of the state

- A screen the user opens every morning loads its first rows before anything heavy (a map, a chart). "I can't wait a lot for the map to load."
- Test lists with the real number of rows (300, not 12).
- Bump the asset version on every stylesheet or script change, or installed phones keep the old one.
