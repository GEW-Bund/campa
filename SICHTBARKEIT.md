# Sichtbarkeit – offene Punkte

Checkliste für technische SEO- und AI-Sichtbarkeit (Repo-unabhängige Schritte):

- [ ] Cloudflare: prüfen, ob Managed robots.txt / Content Signals die neue `static/robots.txt` überschreibt (ggf. deaktivieren, Cache purgen)
- [ ] Cloudflare: Markdown for Agents optional aktivieren (nur falls Pro+ vorhanden) – kein Upgrade nur dafür
- [ ] Google Search Console + Bing Webmaster Tools: Sitemap `https://schule-zeigt-haltung.org/sitemap.xml` einreichen
- [ ] Backlinks von Bündnispartnern (GEW, Greenpeace, T4F, DVPB, BSK) auf https://schule-zeigt-haltung.org/ anfragen
- [ ] SWAG/Nginx: 301-Redirects `www.schule-zeigt-haltung.org` und `schule-zeigt-haltung.gew.app` → `https://schule-zeigt-haltung.org/` (Server-Config, nicht Repo)
- [ ] Optional: Hugo-Output-Format `.md` pro Seite (unabhängig vom Cloudflare-Plan)
