# Brief Stack

A calm reading tool that condenses news articles into layered briefs. Paste an article's link and text, and Claude turns it into a brief you can read at three depths: 10 seconds (TL;DR), 1 minute (key points) or in full (summary, key figures and why it matters).

- **Board view:** briefs grouped by topic, source or week, with topic filters, search and a "Hide read" toggle.
- **Deck view:** one brief at a time, with tabs for each layer and keyboard navigation.
- **Copy button:** a browser bookmark that copies a whole article page in one click, ready to paste into Brief Stack.
- **Reading palette:** soft cream paper, warm charcoal text and one muted sage accent, with briefs set in the Literata book serif. Light and dark modes follow your system setting.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script in one file. |
| `local-runtime.js` | Lets the page run outside claude.ai (see below). On claude.ai it does nothing. |

There is no build step and nothing to install.

## Where it runs

Brief Stack was built as a claude.ai artifact. **The full app runs on claude.ai**, where it saves briefs to your Claude account and uses Claude to write them.

Opened anywhere else (GitHub Pages, a local file or another web host), `local-runtime.js` fills in for claude.ai:

| Feature | On claude.ai | Outside claude.ai |
| --- | --- | --- |
| Browse, filter, search, deck view | Yes | Yes |
| Mark read, remove, undo | Yes | Yes |
| Saving | Your Claude account, on any device | This browser only, in its local storage |
| Adding new briefs (summarizing with Claude) | Yes | No: shows "Claude isn't available" |

Your existing briefs on claude.ai are stored with your Claude account, not in these files, so a copy opened elsewhere starts empty.

## Run it on your computer

Download the folder and open `index.html` in Chrome, Edge, Firefox or Safari. Briefs you keep this way are saved in that browser.

## Publish it with GitHub Pages

1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
3. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/brief-stack/`.

## Licence

No licence has been chosen yet, so by default others may view the code but not reuse it. Add a `LICENSE` file if you want to allow reuse.
