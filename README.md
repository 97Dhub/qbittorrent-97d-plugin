# 97D Search Plugin for qBittorrent

Official community Nova3 search plugin for **[97D](https://97d.org/)** — a fast, clean public adult BitTorrent index covering Real Life (JAV, Chinese/Domestic, Chinese Subtitled, Western, VR/4K), Art (Anime, Manga, Doujinshi, Games), and AI Generated releases.

- **Main site**: https://97d.org/
- **Release / mirror notice page**: https://69r.org/
- **Automation & RSS / Prowlarr guide**: https://97d.org/help

## Features

- Queries the public JSON endpoint (`/api/v3/torrents`) directly — no login, no scraping, no Cloudflare challenge.
- Returns direct `magnet:` links, exact byte sizes, seeder/leecher counts, publish timestamps, and detail page links.
- Compatible with **qBittorrent 4.x / 5.x** and **Python 3.x**.

## Install in qBittorrent

1. Open **qBittorrent** → **View** → **Search Engine**.
2. Click **Search plugins...** (bottom right) → **Install a new one**.
3. Choose **Web link** and paste:
   ```text
   https://raw.githubusercontent.com/97Dhub/qbittorrent-97d-plugin/main/site_97d.py
   ```
   *(Or download [`site_97d.py`](./site_97d.py) and choose **Local file**.)*

> Want Simplified/Traditional Chinese titles by default? Visit https://97d.org/help, switch the site language, and download the localized plugin directly.

## More 97D Tools & Automation

- **Browser Userscript (JAVDb / JAVBus / JAVLibrary / MissAV / DMM → 97D 1-click magnet)**:
  [97Dhub/97d-tools](https://github.com/97Dhub/97d-tools) · [Install on SleazyFork](https://sleazyfork.org/zh-CN/scripts/613038)
- **Stremio Community Addon (24h Popular & Chinese Subs P2P streaming)**:
  [https://stremio.69r.org/](https://stremio.69r.org/)
- **Prowlarr & Whisparr / Custom RSS**:
  Generate a ready-to-paste Prowlarr Cardigann YAML (syncs to **Whisparr**) or custom magnet RSS feed at [https://97d.org/help#feeds](https://97d.org/help?utm_source=github&utm_medium=readme&utm_campaign=qb_plugin#feeds).
- **Telegram Inline Search**: [@go97d_bot](https://t.me/go97d_bot) · Official Channel [@go97d](https://t.me/go97d)

## License

GPL-3.0
