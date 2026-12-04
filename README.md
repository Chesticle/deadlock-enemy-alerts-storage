# Enemy Alerts settings storage

A static page used by the Enemy Alerts Deadlock HUD mod to keep its settings between game launches.

Deadlock's UI scripts can't write files, so the mod loads this page in a hidden in-game browser
panel and asks it to read or write the browser's `localStorage`:

- request: `index.html#ea1.<id>.<op>[.<payload>]` where `op` is `get` or `set`
- answer: the page title, `EA1:` followed by JSON

Requests travel in the URL fragment (after `#`), which browsers never send to the server, so the
settings stay in the game's local browser storage on the player's PC.
