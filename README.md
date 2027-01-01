# Mițu Magicianul: văzut de sus 🧙‍♂️🐱

Mițu, pisica magician, într-o aventură pixel art cu vedere de sus. Totul e făcut doar cu **HTML, CSS și JavaScript**, într-un singur fișier. Personajele, hărțile, fontul și muzica sunt generate din cod; grafica este originală.

![Patru locuri din joc: pădurea, Alpii, gondola din Veneția și Sfinxul](capturi.png)

## Cum joc

Deschide `index.html` în orice browser (dublu-click). Nu trebuie instalat nimic.

| Tastă | Acțiune |
|---|---|
| Săgeți sau W A S D | mers pe pătrățele; o atingere scurtă doar îl întoarce pe Mițu |
| Shift (ținut apăsat) | fugă |
| Spațiu / Z | săritură peste un pătrățel (apă, țepi, tufiș, dușmani); citește semnele și vorbește cu bufnița |
| X / J / K | magie în direcția în care privești; ține ~1 secundă și dă drumul pentru atacul super |
| P / Esc | pauză |
| M | sunet pornit/oprit |

Pe telefon și tabletă apar butoane pe ecran (ține direcția apăsată ca să fugi). Merge și cu unul sau două controllere. Jocul e în **română, engleză și italiană**.

## Doi jucători

| | 🐱 Mițu | 🐦 Gugu |
|---|---|---|
| mers | W A S D | săgeți |
| fugă | Shift stânga | Shift dreapta |
| săritură | Spațiu | L (zboară peste două pătrățele) |
| atac | X / F | K / Enter |

În doi apar porți care se deschid doar împreună: pârghii, cristale și plăci.

## Lumile

| | Niveluri | Surpriza |
|---|---|---|
| Ținutul fermecat | Pădurea fermecată, Lacul de cristal, Zidurile castelului, Turnul dragonului | dragonul |
| Europa | Parisul de poveste, Veneția pe apă, Alpii înzăpeziți, Fiordul trolului | gondola, avalanșa, trolul |
| Asia | Grădina cireșilor, Pădurea de bambus, Marele Zid, Templul leului | zborul cu zmeul, leul chinezesc |
| Africa | Savana aurie, Pe malul Nilului, Valea piramidelor, Templul Sfinxului | cursa pe struți, Sfinxul cu ghicitori |

Fiecare nivel are trei stele, o bomboană ascunsă într-o cutie de lemn și o **cameră secretă** cu o carte poștală. Camera e după un copac sau un zid care sclipește: lovește-l cu magia.

## Ce mai găsești

- **Mițu contra Gugu:** dueluri de un minut, în trei jocuri diferite.
- **Cursa nesfârșită:** alergi singur, tot mai repede; sus/jos schimbi banda. Există și cursa zilei, aceeași pentru toți.
- **Harta lumii, albumul de cărți poștale, catalogul de misiuni, accesorii și un broscoi de deblocat.**
- **Setări:** limbă, sunet, luminozitate, dificultate și poveștile de la început și de la final.

Progresul se salvează în browser.

## Cum modific hărțile

În `index.html` caută `const LEVELS = [`. Fiecare nivel e o hartă din caractere; legenda e chiar deasupra. Toate rândurile unui nivel trebuie să aibă aceeași lungime, iar marginea hărții trebuie să fie din `T` sau `C`.

Pentru testare: `index.html?nivel=7`, `?nivel=4&jucatori=2`, `?cursa=1`, `?cursa=zilei`, `?duel=0`.

## Licență

MIT, vezi [LICENSE](LICENSE).
