# Mockup: Update buttons inside changelog panes (My apps screen)

Interactive HTML mockup of the 2.x "My apps" screen. Each update's changelog pane has its own
Update button at the bottom right, so the update list itself stays free of per-app buttons.

Open `index.html` in any browser (self-contained, works offline). Use the panel on the right to switch:

1. **Pane for every update**: apps without a changelog still get a pane, only to hold the Update button.
2. **Pane for every update + changelog link**: as 1, but if there's no "What's new" text, the pane links
   to the app's changelog URL, as the app details screen does.
3. **Only apps with a changelog**: apps without "What's new" text get no pane, so no Update button here.

URL parameters: `?v=1|2|3`, `&dark=1`, `&bare=1` (screen only, fills the window, for recording),
`&zoom=2`.

The sample apps are made up. Tidepool Weather and Pocket Ledger have only a changelog URL.
Orbit Podcasts has no changelog at all.

`screenshots/` and `videos/` were rendered from this page with Playwright. `src.html` is the
same page without the embedded Roboto font.
