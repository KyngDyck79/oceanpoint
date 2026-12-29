# Ocean Point — adult modeling agency (demo site)

Static application funnel. No server: every submission is posted from the browser straight to
the agency's private Telegram intake chat (`dummies`) as a formatted record plus the raw files
(ID front, ID back, holding selfie, verification video, portfolio).

- `index.html` — landing + 6-step application wizard + success screen
- `styles.css`, `app.js` — design system and flow logic
- `img/` — hero imagery, `_test/` — dummy files for testing the funnel

Bot token and chat id live at the top of `app.js` (`CONFIG`). Override them at
`?admin=1` if the bot is ever rotated. Bot API caps an upload at 50 MB, so files are
checked at 45 MB in the client before send.
