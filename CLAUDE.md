# Träbyggarnas webbsida

Hemsida för byggföretaget Träbyggarna i Örnsköldsvik, som bygger nya privathem i trä. Rakel bygger sidan och har aldrig byggt en hemsida förut: förklara steg för steg, på svenska och enkelt.

## Så ska du förklara för Rakel
Rakel är inte utvecklare och kan inte tekniska ord. Tekniska termer får användas, men förklara dem i samma mening eller stycke med vardagliga ord, varje gång de dyker upp i ett nytt samtal. Säg också vad saken betyder för henne (syns det på sidan eller inte?).

Exempel på hur termer kan förklaras:
- **Git** – ett program som håller koll på alla ändringar i sidans filer, som en historik man kan gå tillbaka i.
- **Commit** – skapa en sparpunkt: "så här såg filerna ut just nu", med en kort beskrivning. Finns bara på datorn tills den laddas upp.
- **Push** – ladda upp ändringarna i molnet (till GitHub). För den här sidan betyder det också att demon publiceras.
- **GitHub** – en webbplats där filerna för sidan sparas på nätet.
- **Förråd (repository/repo)** – projektets "mapp" på GitHub: `rakelsoderberg-boop/Trabyggarna`.
- **Gren (branch), `main`** – en version av filerna. `main` är huvudversionen, den som publiceras.
- **GitHub Pages** – GitHubs gratistjänst som visar filerna som en riktig hemsida på nätet.
- **GitHub Actions / workflow** – en instruktionsfil som GitHub följer automatiskt, här: "lägg ut mappen Webbsida som hemsida varje gång något laddas upp".
- **Publicera / deploy** – att göra sidan synlig för alla på internet.

## Commit och push
- **Commit:** gör commits själv, utan att fråga, när en ändring är klar och fungerar. Skriv en kort beskrivning på svenska och berätta för Rakel vad som sparats.
- **Push:** föreslå en push när det är rimligt, t.ex. när en ändring är klar och kontrollerad, men fråga alltid Rakel först och vänta på ett ja. Varje push publicerar sidan på demon (se "Publicering" nedan).

## Publicering
- Demon (utkastet, inte färdiga sidan): https://rakelsoderberg-boop.github.io/Trabyggarna/
- Varje push till `main` publicerar automatiskt mappen `Webbsida/` på demon, via `.github/workflows/pages.yml`. GitHub Pages-källan (Settings → Pages → Source) är "GitHub Actions".
- Inloggningsnyckeln på Rakels dator (en "Personal Access Token", ungefär ett lösenord för program) saknar rätten "workflow". Ändringar i `.github/workflows/` går därför inte att pusha härifrån: gör dem på GitHub.com i stället (Rakel är inloggad i webbläsarpanelen).

## Filer
Sidan ligger i mappen `Webbsida/` (se "Publicering" ovan). Gamla `docs/` används inte längre.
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
