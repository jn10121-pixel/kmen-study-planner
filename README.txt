STUDY PLANNER – PWA BALÍČEK

Obsah:
- index.html: aktuální aplikace
- manifest.webmanifest: instalace na plochu iPhonu
- sw.js: offline cache
- icons/: ikony aplikace

DŮLEŽITÉ:
Aplikace musí být zveřejněna na stabilní HTTPS adrese (např. GitHub Pages). Samotný ZIP ani otevření HTML z přílohy nevytvoří stabilní adresu.

Po zveřejnění:
1. Otevři adresu aplikace v Safari na iPhonu.
2. Klepni na Sdílet.
3. Zvol Přidat na plochu.
4. Spouštěj aplikaci už jen ikonou na ploše.

Ukládání v localStorage zůstává na konkrétní doméně a v konkrétním prohlížečovém úložišti. Před přechodem na novou adresu nejprve exportuj zálohu JSON ze stávající aplikace, pokud v ní máš důležitý pokrok. Po instalaci na nové adrese zálohu importuj.
