**English** · [简体中文](隐私与存储)

# Privacy and Storage

## No network, no permissions

Islet's manifest asks for **no permissions** and **no host access**. Everything it needs, including the 223 official sites and all icons, is built into the extension.

The only exception is the optional daily quote (**Show Hitokoto**), which asks hitokoto.cn for a quote on each new tab. It's off by default, and its setting says it uses the network.

Searching and opening sites goes to the site or engine you chose, exactly like typing the address yourself.

## Where your data lives

Your settings, tiles, custom engines and search history are stored in your browser's local storage, on your device only. Nothing is synced or uploaded.

- Removing Islet deletes this data. Use **Settings → System → Settings Backup → Export** first if you want to keep it.
- Search history keeps your last 50 searches; clear it any time in **Settings → System**.
- Private windows use separate storage, which the browser deletes when you close them.
