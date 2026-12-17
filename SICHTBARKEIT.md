# Sichtbarkeit – Checkliste

Technische SEO- und AI-Sichtbarkeit für https://schule-zeigt-haltung.org/

## Erledigt

- [x] Cloudflare: `static/robots.txt` wird ausgeliefert; Managed robots.txt / Content Signals überschreiben sie nicht (live geprüft)
- [x] SWAG/Nginx: 301-Redirects `www.schule-zeigt-haltung.org` und `schule-zeigt-haltung.gew.app` → `https://schule-zeigt-haltung.org/` (Server-Config, nicht Repo; Webhook-Pfad auf gew.app bleibt erhalten)
- [x] Deploy-Script: baut in Temp-Ordner + `rsync --delete` ins Webroot (entfernt stale Dateien; Server-Config, nicht Repo)

## Offen

- [ ] Cloudflare: Markdown for Agents optional aktivieren (nur falls Pro+ vorhanden) – kein Upgrade nur dafür
- [ ] Google Search Console + Bing Webmaster Tools: Sitemap `https://schule-zeigt-haltung.org/sitemap.xml` einreichen
- [ ] Backlinks von Bündnispartnern (GEW, Greenpeace, T4F, DVPB, BSK) auf https://schule-zeigt-haltung.org/ anfragen
- [ ] Optional: Hugo-Output-Format `.md` pro Seite (unabhängig vom Cloudflare-Plan)
