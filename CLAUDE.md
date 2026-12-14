# Träbyggarnas webbsida

Hemsida för byggföretaget Träbyggarna i Örnsköldsvik, som bygger nya privathem i trä. Rakel bygger sidan och har aldrig byggt en hemsida förut: förklara steg för steg, på svenska och enkelt.

## Filer
Sidan ligger i mappen `Webbsida/`. GitHub Pages publicerar den mappen via `.github/workflows/pages.yml` (Pages-källan på GitHub ska vara "GitHub Actions"). Gamla `docs/` används inte längre.
- `Webbsida/index.html` – hela sidan (HTML, CSS och JavaScript i en fil)
- `Webbsida/img/` – bilder: `entre.jpg` (toppbild), `hornet.jpg`, `fonster.jpg`, `badrum.jpg`, `handfat.jpg` (projektgalleri), `bjork.jpg` (Om oss), `logo.png` (loggan som genomskinlig mask)

## Designbeslut
- Stil: som en arkitektbyrås sida – stora bilder, mycket luft, clean.
- Färger (från huset på bilderna och loggan): kolsvart `#1f1d1b`, cederbrunt `#8a4f2c` (accent), varmgrått `#e3e0da` (loggans bakgrund), vitt.
- Rubriker: Bodoni Moda (Google Fonts), VERSALER, `letter-spacing:-.072em` (samma som loggan i Canva), `word-spacing:.2em`.
- Brödtext: Assistant ExtraLight (200) från Google Fonts.
- Loggan visas via CSS-mask (`img/logo.png`) i `currentColor`: vit på toppbilden, svart när man scrollat.

## Typsnitt och licenser
- Loggans typsnitt är Bodoni FLF och Rakels önskade brödtext är OS Aran (Canva). Ingen av dem har en tydlig licens för hemsidor – använd dem inte som webbfonter utan köpt webblicens. Därför används Bodoni Moda och Assistant.

## Sektioner (i ordning)
Toppbild, intro, Projekt ("Villa i svart trä", galleri), Film (platshållare, ligger kvar men ej i menyn), Så bygger vi (5 steg), Recensioner, Om oss, Kontakt (formulär), sidfot.
Meny: Projekt, Så bygger vi, Recensioner, Om oss, Kontakt.

## Platshållare som ska bytas
- Recensioner: inga påhittade – endast riktiga kundrecensioner.
- Om oss-text, kontaktuppgifter (telefon, e-post, adress), projektets ort/år/storlek.
- Filmen, formuläret (skickar inget ännu).

## Nästa steg
1. Lägga upp i GitHub-förrådet `rakelsoderberg-boop/Trabyggarna`.
2. Fler husprojekt: sortera Rakels bilder per hus (via GPS/datum i bildernas EXIF) i mappar, sedan ett projektgalleri per hus.
3. Inspiration från Instagram @trabyggarnaovik: natur, Höga kusten, årstider, hantverk/teamet.
4. Publicera med GitHub Pages (via GitHub Action från `Webbsida/`) och eventuellt egen domän.
