# APL TV's public TV guides

Every 6 hours, GitHub Actions reads the public TV guides of 63 countries (iptv-epg.org, then epg.pw) and sends them,
made small, to APL TV's data server (`apl-tv-data` on Cloudflare). The screens then ask the server for their
channels only, instead of downloading and reading the whole files (the United States' is 60 MB compressed).

- `compile.mjs`: `node compile.mjs fr gb` writes two countries to `out/` and checks them; `--upload <server>` sends
  them (only from this workflow: the server checks GitHub's signature of the run, no password nor key anywhere).
- `.github/workflows/guides.yml`: every 6 hours, or by hand (Actions › TV guides › Run workflow).

The source is in APL TV's `tools/guides` (with `tools/data`, the server).
