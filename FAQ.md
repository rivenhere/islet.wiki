**English** · [简体中文](常见问题)

# FAQ

### Typing on a new tab goes to the address bar, not Islet

Browsers keep focus in the address bar on new tab pages from extensions, and pages can't take it. Press **Ctrl+K** to jump to Islet's search box, or turn on **Focus search on new tab (experimental)** in [Settings](Settings#experimental-focus-search-on-new-tab).

### Chrome says `CRX_REQUIRED_PROOF_MISSING`

You opened the `.crx` from a download link. Unzip `islet-vX.Y.Z-chrome-crx.zip` and drag the `.crx` onto `chrome://extensions` with Developer mode on, or use the unpacked zip. See [Installation](Installation).

### Chrome on Linux won't load the folder

Make sure you unzipped the **chrome** zip, not the firefox one. The Firefox version has settings that Chrome on Linux refuses.

### Islet disappeared after restarting Firefox

Firefox removes temporary add-ons on restart. Load `manifest.json` again from `about:debugging`.

### A site I need isn't listed

Add it as a [quick navigation tile](Quick-Navigation), and [request it](https://github.com/rivenhere/islet/issues/new?template=site_request.yml) for the official list. Only official sites are accepted.

### A listed site's address changed or doesn't work

[Report it](https://github.com/rivenhere/islet/issues/new?template=site_problem.yml).

### Some sites don't open, or ask me to log in

Some official sites are limited by region (such as Yahoo! JAPAN outside Japan) or need an account for search (such as JD). Islet opens the official address; what the site shows depends on the site.

### How do I move my settings to another browser?

**Settings → System → Settings Backup → Export**, then **Import** the file in the other browser.
