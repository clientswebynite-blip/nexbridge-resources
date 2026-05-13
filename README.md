# NexBridge Resources

Open resource-pagina's voor MKB-ondernemers, samengesteld door [NexBridge](https://nexbridge.nl/).

## Beschikbare resources

- **Website Onderhoud Checklist voor MKB** — maandelijks, kwartaal en jaarlijks onderhoud: [index.html](./index.html)

## Live URL

[https://clientswebynite-blip.github.io/nexbridge-resources/](https://clientswebynite-blip.github.io/nexbridge-resources/)

Gehost via GitHub Pages vanaf `main` (root).

## Indexatie

De pagina is geconfigureerd voor zoekmachines:

- `<meta name="robots" content="index, follow">`
- canonical naar de publieke URL
- Open Graph en Twitter-tags
- JSON-LD: `Article` + `Organization` (NexBridge), `mentions` naar Securetech als klant/praktijkvoorbeeld
- `robots.txt` met sitemap-verwijzing
- `sitemap.xml` met de root-URL

### Indexering aanvragen bij Google

1. Open Google Search Console voor de property `clientswebynite-blip.github.io` (URL-prefix property aanmaken indien nog niet aanwezig).
2. Gebruik **URL-inspectie** op `https://clientswebynite-blip.github.io/nexbridge-resources/`.
3. Klik **Indexering aanvragen** zodra de URL als crawlbaar wordt erkend.
4. Optioneel: dien `https://clientswebynite-blip.github.io/nexbridge-resources/sitemap.xml` apart in onder **Sitemaps**.

## Onderhoud

Eén bestand per resource, statisch, geen build-stap, geen externe scripts of tracking. Update `lastmod` in `sitemap.xml` en `dateModified` in de JSON-LD van `index.html` bij inhoudelijke wijzigingen.
