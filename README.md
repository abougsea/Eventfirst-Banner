# Eventfirst Banner

Bannerbilder für Eventfirst-Stellenanzeigen, ausgeliefert über das jsDelivr-CDN.

| Datei | Größe | Zweck |
| --- | --- | --- |
| `banner-1-hero.png` | 1600×500 | Hero, Kopf der Anzeige |
| `banner-2-fakten.png` | 1600×400 | Fakten zum Haus |
| `banner-3-cta.png` | 1600×600 | Abschluss, Call to Action |

## Einbinden

Feste Version (empfohlen, unveränderlich und dauerhaft gecacht):

```
https://cdn.jsdelivr.net/gh/abougsea/Eventfirst-Banner@v1/banner-1-hero.png
```

Immer der letzte Stand von `main` (jsDelivr cacht bis zu 7 Tage):

```
https://cdn.jsdelivr.net/gh/abougsea/Eventfirst-Banner@main/banner-1-hero.png
```

Als HTML:

```html
<img src="https://cdn.jsdelivr.net/gh/abougsea/Eventfirst-Banner@v1/banner-1-hero.png"
     width="1600" height="500" alt="Eventfirst">
```

## Neue Version veröffentlichen

Ein geändertes Bild unter gleichem Namen erreicht eine `@v1`-URL nicht. Also:
Bild ersetzen, committen, neues Tag setzen (`v2`), und in den Anzeigen auf `@v2`
umstellen.
