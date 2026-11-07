**English** · [简体中文](常见问题)

# FAQ

### Typing on a new tab goes to the address bar, not Islet

Browsers keep focus in the address bar on new tab pages from extensions, and pages can't take it. Press **Ctrl+K** to jump to Islet's search box, or turn on **Focus search on new tab (experimental)** in [Settings](Settings#experimental-focus-search-on-new-tab).

### Chrome says "This extension is not listed in the Chrome Web Store and may have been added without your knowledge."

Chrome disabled the `.crx` install because it doesn't come from the Chrome Web Store, and it won't let you turn it back on. This happens mostly on Windows and macOS. Remove Islet from `chrome://extensions` and install the [unpacked zip](Installation#chrome--edge-unpacked-zip-every-system) instead.

The unpacked version counts as a different extension, so it starts with default settings. If you exported a backup before, import it under **Settings → System → Settings Backup**.

### Chrome says "Your file couldn't be accessed. It may have been removed, edited, or deleted."

Islet was installed from the unpacked zip, and its folder was moved or deleted. Chrome loads Islet from that folder every time, so it needs to stay in place.

Unzip `islet-vX.Y.Z-chrome.zip` again **into the same place** with the same folder name, then click the reload icon on Islet's card in `chrome://extensions`. Your settings are kept, because Chrome ties them to the folder's location. Don't click **Remove** first: that deletes Islet's settings. If you can't restore the old location, remove the card and use **Load unpacked** on the new folder; Islet then starts with default settings.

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
