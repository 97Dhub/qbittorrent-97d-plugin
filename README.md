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

## License

GPL-3.0
