**English** · [简体中文](官网直达)

# Official Site Shortcuts

Search results often put pirated software, bundled downloads and phishing pages above the real site. Islet ships a hand-reviewed list of **223 official sites**, so you can go straight to the real one.

## Go to a site: `/key`

Type `/` followed by a site's short name and press **Enter**.

![Typing /gh shows GitHub](images/route-key.png)

| You type | Opens |
|---|---|
| `/github` or `/gh` | https://github.com |
| `/youtube` or `/yt` | https://www.youtube.com |
| `/wiki` | Wikipedia in your interface language |
| `/淘宝` | https://www.taobao.com |

- Each site has a **key** (shown on the right of the row, like `/github`) and often short **aliases** (`/gh`). Both work, and case doesn't matter.
- If what you typed is the start of only one site's key, Enter opens that site.
- Some sites open a different page per interface language, such as Apple (`apple.com.cn` in Chinese, `apple.com/jp/` in Japanese).

You don't need the `/`: typing a site's name also lists it in the dropdown, where you can pick it with ↓ and Enter.

## Go deeper: parameters

Many sites accept parameters after `?`, like a web address:

![/gh?user=vuejs&repo=core](images/route-params.png)

| You type | Opens |
|---|---|
| `/gh?user=vuejs` | https://github.com/vuejs |
| `/gh?user=vuejs&repo=core` | https://github.com/vuejs/core |
| `/yt?q=lofi` | YouTube search for "lofi" |
| `/reddit?sub=linux` | https://www.reddit.com/r/linux |
| `/wiki?title=Tokyo` | The Tokyo article, in your interface language |
| `/wiki?lang=fr&title=Paris` | The French article on Paris |
| `/amazon?q=keyboard` | Amazon search, on your language's Amazon store |

- `q` is almost always **search**, and `user` a **profile**. Other names depend on the site (`repo`, `sub`, `pkg`, `title`…).
- Order doesn't matter: `?repo=core&user=vuejs` works too.
- Type spaces and symbols as they are: `/gpt?q=c++ tutorial` keeps the `++`.
- If the parameters don't match any route, the site's home page opens. Extra parameters are passed through to the site.

To see a site's parameters, look it up in [`sites.json`](https://github.com/rivenhere/islet/blob/main/src/data/sites.json) under `params`.

## Site not listed?

![An unlisted /key](images/route-miss.png)

An unknown `/key` says so in the dropdown, and Enter searches the web for it instead. Use **Request it** to ask for the site to be added, or add it yourself as a [quick navigation tile](Quick-Navigation).

Only official sites are listed: no mirrors, download portals, short links, referral links or NSFW sites. See the [contributing guide](https://github.com/rivenhere/islet/blob/main/CONTRIBUTING.md#contributing-official-sites) to propose one.

## Backup official addresses

Some companies run more than one official domain. When a site has backup addresses, its row shows a **Backup** label.

- **Enter** always opens the main site.
- **Alt+Enter**, or clicking **Backup**, opens a chooser with the main site selected. Use ↑ / ↓ and Enter to pick one, or Esc to go back.
- Islet never switches on its own, and doesn't remember your choice.
