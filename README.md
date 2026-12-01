# rangdhonu-playlist

rangdhonu-playlist is a Bangla IPTV playlist built from the public Rangdhonu playlists. It holds `rangdhonu-playlist.m3u8` and a combined copy, `combined-playlist.m3u8` (about 96 KB), with Bangla channels grouped by category and an EPG link to the iptv-org Bangladesh guide, plus `update.py`, a small script that fetches the two upstream Rangdhonu playlist files and merges them into the combined file; a scheduled GitHub Actions workflow runs the update.

## Links

- [combined-playlist.m3u8](https://raw.githubusercontent.com/tunnabri-ops/rangdhonu-playlist/main/combined-playlist.m3u8)
- [Upstream Rangdhonu playlists (public-iptv-org/BD)](https://github.com/public-iptv-org/BD)
- [BDIX-IPTV (maintained playlist)](https://github.com/tunnabri-ops/BDIX-IPTV)
- [iptv-bangladesh (maintained playlist)](https://github.com/tunnabri-ops/iptv-bangladesh)
