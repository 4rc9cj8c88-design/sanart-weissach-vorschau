# SanArt GmbH — Referenz-Projekt

**Branche:** Sanitär · Heizung · Bauflaschnerei · Solar- & Regenwassertechnik
**Ort:** Hindenburgstr. 3, 71287 Weissach
**Kontakt:** Tel (0 70 44) 97 47 00 · Fax (0 70 44) 97 47 02 · info@sanart-weissach.de
**Erstellt:** 29.06.2026
**Paket:** Cinematic Scroll-Website (One-Pager)

## Konzept
Scroll-Website, bei der sich beim Scrollen **ein Bad in 5 Bauphasen selbst fertig baut**:
Rohbau → Heizung/Fußbodenheizung → Sanitärmontage → Ausbau/Details → fertig gestylt.
Jede Phase steht für eine Leistung. Danach: kurze Einleitung, Leistungen (4 Karten), Kontakt.

## Technik
- Eine self-contained `index.html` (kein Build-Schritt)
- **Lenis** (Smooth Scroll) + **GSAP/ScrollTrigger** (via CDN)
- Canvas-„Stage-Progression"-Engine: weicher Crossfade + durchgehender Zoom über 5 Bilder,
  Captions pro Phase, Fortschritts-Indikator 01–05
- Warm-helle Premium-Palette (Akzent Clay `#a06a47`), Schriften Cormorant Garamond + Inter
- Nav schaltet über der dunklen Kontaktsektion automatisch auf hell
- Gebaut mit dem eigenen Skill **„cinematic-scroll-showcase"**

## Dateien in diesem Ordner
- `index.html` — der vollständige Code

## Bilder / lauffähige Version
Die 5 Bad-Bauphasen sind **KI-generierte Bilder** (ChatGPT). Binärdateien lassen sich über die
Drive-Anbindung nicht hochladen — die **komplette, lauffähige Seite inkl. Bilder** liegt lokal:

- Ordner: `~/Desktop/sanart-weissach/` (`index.html` + `img/raw1–5.png`)
- Archiv: `/tmp/SanArt-Website.zip` (584 KB, Bilder als JPG)

`index.html` rendert nur mit dem `img/`-Ordner im selben Verzeichnis.

## Hinweise
- **Texte = Platzhalter-Marketing** — vor Kundenfreigabe prüfen/anpassen.
- **Bilder = KI-Demos** — für echte Veröffentlichung echte Projektfotos verwenden.
- Für eine klickbare **Live-Referenz** kann die Seite auf GitHub Pages deployt werden (wie Lumio).
