**English** · [简体中文](搜索)

# Search

The search box is the center of Islet. Type and press **Enter** to search the web with the current engine.

## Going to an address

Type an address and press **Enter** to open it directly instead of searching. It isn't added to search history.

- Addresses starting with `https://` or `http://` always open.
- `localhost` and IP addresses open too, with an optional port and path: `localhost:3000`, `192.168.1.1`.
- A domain without `https://`, such as `github.com` or `bbc.co.uk/news`, opens when it ends in a common ending (`.com`, `.org`, `.net`, `.io`, `.dev`, `.app`, `.ai`, `.cn`, `.jp`, `.uk` and others).
- Endings that are also file extensions are searched instead, so `readme.md`, `main.py` and `vue.js` stay searches. For a site on a less common ending, type `https://` in front.

## Search engines

The engine is shown on the left of the box, such as `bing://`. Click it to switch.

![Engine switcher](images/engine-switcher.png)

- Built in: Bing, Google, Baidu and DuckDuckGo.
- The current engine is highlighted, and the one under your mouse gets a subtler shade, so you can always tell them apart.
- Add your own in **Settings → System → Custom Search Engines**: give it a name and a URL with `%s` where the search term goes, such as `https://search.brave.com/search?q=%s`.
- Your choice is saved as the default engine.

## The dropdown

While you type, a dropdown shows matching [official sites](Official-Site-Shortcuts) and your search history: up to 5 sites and 8 rows in total.

![Typing "git" shows GitHub, GitLab and Gitee](images/search-keyword.png)

Matching looks at each site's short name (key), aliases, name and description, in every language. So `git` finds GitHub, GitLab and Gitee, and typing in Chinese or Japanese finds sites by their translated names.

Use **↑ / ↓** to move through the rows and **Enter** to open one, or click it.

## Search history

Islet remembers your last 50 searches, only on your device.

![Recent searches in the dropdown](images/history.png)

- With an empty box, press **↓** or click the box to see recent searches.
- While typing, matching past searches appear under the sites.
- Remove one entry with its **×** button, or all of them with **Clear** in **Settings → System**.
- Turn suggestions off with **Search History Suggestions** in the same place.

History isn't shown while you type a `/shortcut` or a `tags:` filter.

## How links open

| Keys | Opens in |
|---|---|
| **Enter** | The current tab (or a new tab if **Open in new tab** is on in Settings) |
| **Ctrl+Enter** (⌘ on Mac) | The opposite of the setting, just this once |
| **Shift+Enter** | A new window |

Quick navigation tiles follow the same setting, and Ctrl-click or middle-click opens them in a new tab.

## Focus

The search box is focused automatically when the page loads, on reload and when you come back with Back, so you can type right away. Recent searches stay closed until you type, click or press ↓.

On a brand-new tab, the browser keeps focus in its own address bar, and a page isn't allowed to take it. Press **Ctrl+K** (⌘K) to jump to Islet's search box, or turn on the experimental **Focus search on new tab** setting (see [Settings](Settings#experimental-focus-search-on-new-tab)).

Coming back to Islet with Back clears the box, so it doesn't show your old query.
