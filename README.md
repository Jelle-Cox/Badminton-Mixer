# Badminton Mixer

A personal badminton rotation app for 4–12 players. It runs in the browser and can be added to an iPhone Home Screen.

## Using the app

- Tap a player to include or exclude them. Add extra players using the name field.
- Select 4–12 players and generate a round. Generate the next round when you are ready; use **Undo round** to remove the most recent one.
- To change the current round, tap a player's name and choose another player to swap their assignments. Use the menu switch to enable or disable swapping.
- Session balance shows games played and scorekeeping turns. Expand a round in session history to see its matches. Reset the session to clear the rounds and statistics while keeping the player list.
- Open the menu to change the language (Dutch or English) or select a theme. Dutch and Dark are the defaults.

The rotation prioritizes new doubles partnerships, then less-repeated partnerships. It also considers opponents, singles and scorekeeping when choosing between comparable rounds. It samples possible rounds and does not guarantee that every partnership will occur.

| Players | Each round |
| --- | --- |
| 4 | One doubles match |
| 5 | One doubles match and one scorekeeper |
| 6 | One doubles and one singles match |
| 7 | One doubles and one singles match, plus one scorekeeper |
| 8 | Two doubles matches |
| 9 | Two doubles matches and one scorekeeper |
| 10 | Two doubles and one singles match |
| 11 | Two doubles and one singles match, plus one scorekeeper |
| 12 | Three doubles matches |

## iPhone

Open the published site in Safari, tap **Share**, and choose **Add to Home Screen**. Visit it online at least once so its service worker can cache the app for offline use. Browser and iOS storage management can remove cached data.

Player names, settings, and session history are stored in the browser on that device. They do not automatically sync between devices or browsers. Clearing site data removes them.

## GitHub Pages

In the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub will show the site address after deployment. No build step is required. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the icon files together in the repository root.

The service worker uses a versioned cache. When changing app files, update the cache version in `sw.js` so installed copies can refresh their offline files.

GitHub Pages sites may be publicly accessible, even when used for personal purposes. Do not put private information in the repository.
