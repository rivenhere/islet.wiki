**English** · [简体中文](设置)

# Settings

Open settings with the icon in the top right, or **Ctrl+,** (⌘, on Mac). Close with **Esc** or the ×. Changes apply immediately and are saved on your device.

## Clock

![Clock settings](images/settings-clock.png)

| Setting | Options |
|---|---|
| Time Format | 24-hour or 12-hour |
| Font Size | Small, medium or large |
| Show Seconds / Date / Weekday | On or off |

## System

![System settings, part 1](images/settings-system.png)

| Setting | What it does |
|---|---|
| Language | English, 简体中文 or 日本語 |
| Search Engine | The default engine (also switchable from the search box) |
| Search History Suggestions | Show past searches in the dropdown; **Clear** deletes them all |
| Official site shortcuts | Turn the [official site list](Official-Site-Shortcuts) and `/key` routes on or off |
| Open in new tab | Open searches and sites in a new tab instead of the current one |

![System settings, part 2](images/settings-system-2.png)

| Setting | What it does |
|---|---|
| Focus search on new tab (experimental) | See below |
| Appearance | Light, dark, or follow the system |
| Show Hitokoto (online) | A daily quote under the search box. It's the only feature that uses the network (it asks hitokoto.cn for a quote), so it's off by default |
| Show Quick Nav | Show or hide the [quick navigation](Quick-Navigation) tiles |
| Auto-hide Settings Button | Hide the settings icon after a second; it comes back when the mouse is in the top-right corner |

### Experimental: Focus search on new tab

On a new tab, the browser keeps keyboard focus in its address bar, and a page can't take it. With this setting on, a new tab reloads itself once, and the reloaded page is allowed to focus the search box, so you can type into Islet right away.

The cost: the address bar shows the extension's address (`chrome-extension://…`) instead of staying empty, and the page loads twice, which can show a brief flash. Without it, press **Ctrl+K** to jump to the search box.

### Quick Navigation and Custom Search Engines

![Custom engines and backup](images/settings-system-4.png)

- **Quick Navigation** lists your tiles, with **Edit**, delete and **Add Shortcut**.
- **Custom Search Engines**: enter a name and a URL with `%s` where the search term goes, then **Add**. For example: `Brave` and `https://search.brave.com/search?q=%s`. New engines appear in the engine switcher.

### Settings Backup

- **Export** downloads `islet-settings.json` with all your settings, tiles, custom engines and search history.
- **Import** loads such a file. Each value is checked first, so a broken or edited file can't break Islet; invalid values are skipped.

Use it to move Islet to another browser or computer.

## About

![About](images/settings-about.png)

A short introduction, the number of listed sites, a link to submit a site, and the [keyboard shortcuts](Keyboard-Shortcuts).
