# Nectarine: agent notes

Static archive of Nectarine, the demoscene radio (www.scenemusic.net, nectarine.ojuice.net,
2000-2006), served by the classic ASP engine id3 over SQL Server 2000 (databases NECTARINE and
OJUICE). Same approach and hosting as `~/Code/OrangeJuiceV3` (template: read its README first).
GitHub repo `ChanOJ/Nectarine` (public), hostname `nectarine.sauthier.family`, bunny storage
and pull zone `nectarine`, Proton Pass item `Nectarine-tofu-state-passphrase` (vault `OldSites`).
Context of the whole id3/id3x family: `~/Code/id3x/AGENTS.md`.
Shared rules of generated-site repositories (committed `site/`, `publish.sh`, checks, raw originals
kept out, never deploy by hand): skill `old-sites-orchestrator`.

## Hard rules

- Inputs come only from the shared raw store `~/Code/id3x/raw` (setting `RAW` in
  `scripts/statify.py`, or `$ID3X_RAW`), never from the NAS.
- Also never publish the stream server address or the FTP credentials hard-coded in admin
  blocks. `private/` (notes, Wayback captures) is git-ignored.

## Layout

- `scripts/id3render/engine.py`: the id3 template engine (port of `id3/cgi/_f.asp`), French
  dates (`SetLocale("fr")`) and cp1252 URL encoding for this classic ASP site.
- `scripts/id3render/nec.py`: the NEC data macros over SQLite (port of `id3/nec_exec.asp`,
  `nec_queries.asp`, `nec_funcs.asp`); `redact()` strips private columns.
- `scripts/statify.py`: crawl, static names, link rewriting, forms, assets, search indexes,
  removal-request footer, then `scripts/seo.py` (robots.txt, sitemap.xml).
- `scripts/mdf/`: MDF reader (with torn-page repair, needed for SCENEMUSIC and NFORUM).
