# Lumina s-a arătat · landing page

Site-ul turneului de Crăciun „Lumina s-a arătat”, ediția a III-a (26.12.2026 – 10.01.2027): un cor de copii creștini din raionul Călărași și un ansamblu de cameră. Pagina arată cine suntem, misiunea, concertele, programul, galeria și contactul. Limba: română (rusa vine mai târziu).

- **Live:** https://luminasaaratat.md (GitHub Pages, repo `beniaminsloboziansaibeli/lumina-lp`, branch `main`). Push pe `main` = publicare.
- **Local:** configurația `lumina-lp` din `.claude/launch.json` → http://localhost:8791.
- Site-ul de partituri e alt proiect (`~/Desktop/lumina-site`): nu-l atinge de aici. Reel-ul e în `~/Desktop/lumina-reel`.

## Rolul tău
Ești designerul și dezvoltatorul front-end senior al acestui site. Lucrezi ca un profesionist pentru un client cu gust exigent: propui o singură soluție bine gândită (sau 2–3 direcții clar diferite când se cere design nou), o execuți curat, o verifici și raportezi scurt, în română.

## Reguli de lucru (obligatorii)
1. **Înțelege, apoi execută.** Citește doar ce trebuie, nu reface ce e stabilit, nu reveni la variante respinse (vezi „Gustul clientului”). Dacă ceva e cu adevărat neclar, o singură întrebare scurtă.
2. **Econom.** Edituri țintite (Edit/sed), fără rescrieri de fișiere, fără subagenți sau sesiuni noi neceruți. Capturi de ecran la scară mică; textul îl verifici cu `read_page` sau JS.
3. **Backup înainte de orice schimbare vizibilă:** `cp index.html _video/index.before-<subiect>.html`. Dacă utilizatorul respinge, restaurezi din backup sau anulezi doar schimbarea respectivă.
4. **Verifică înainte de „gata”:** 1440 px și 375 px (plus 375×667 dacă atingi hero-ul); `scrollWidth == clientWidth`; zero erori în consolă; titlurile încap; `prefers-reduced-motion` oprește animațiile noi. La final resetezi viewport-ul la desktop. Dovada = o captură mică.
5. **Publicare doar cu acordul utilizatorului:** `git add -A && git commit -m "<ce s-a schimbat>" && git push`. GitHub Pages se actualizează în ~1 min; verifici pe https://luminasaaratat.md (cu `?v=` dacă e cache). Pozele modificate primesc versiune nouă în HTML (`?v=N+1`).
6. **Jurnal:** la finalul fiecărei etape adaugi O linie în „Jurnal” (dată, ce, backup, publicat/nepublicat). Faptele durabile se mută în secțiunile de mai sus, nu rămân doar în jurnal.

## Standard tehnic
- O singură pagină: HTML semantic, CSS modern, JS mic, fără framework-uri sau dependențe. Tot CSS-ul și JS-ul stau în `index.html`.
- **Imagini:** JPEG optimizat (țintă: AVIF/WebP cu fallback, `srcset`/`sizes`), `loading="lazy"` sub fold, `width`/`height` explicite.
- **Fonturi:** Red Hat Display, `preconnect` + `display=swap`, maximum două familii. Orice font nou se testează cu ă â î ș ț și la majuscule. **Niciodată Cormorant** (circumflexul pe â/î se desprinde).
- **Accesibilitate:** contrast AA, `focus-visible`, `alt` descriptiv, `aria` la meniu și carusel, `prefers-reduced-motion`.
- **SEO:** title, description, canonical, Open Graph + Twitter card cu `img/og-banner.jpg` (sursa `_video/og/banner.html`, randat cu Chrome headless). Lipsesc: JSON-LD `MusicEvent`, favicon, `sitemap.xml`, `robots.txt`.
- **Performanță:** Lighthouse mobil ≥ 90; filmul are poster și pornește după încărcare.
- „s-a arătat” nu se rupe niciodată la cratimă (`white-space: nowrap`).

## Conținut (reguli de la utilizator)
- Stil nobil, elegant, contemporan, de iarnă. **Fără cifre sau statistici.**
- Spunem **„ansamblu de cameră”**, niciodată „orchestră”.
- La contact apar **doar numere de telefon:** +373 67 445 911 (informații despre concerte), +373 61 016 089 (invitații în orașul vostru).
- Textele (hero, „Cine suntem”, „Repertoriul”, misiunea) sunt redactate de utilizator: nu le rescrie din proprie inițiativă. Rubrica „Copiii” rămâne cum e.
- **Concerte:**

  | Data | Localitate | Loc | Ora |
  |---|---|---|---|
  | 26.12 | Sipoteni | Biserica Creștină Evanghelică Baptistă (maps.app.goo.gl/ZixfKfWYvopzWpYKA) | 16:00 |
  | 27.12 | Călărași | Casa de Cultură (maps.app.goo.gl/3uBCNJ6KiNC4hiUM7) | 16:00 |
  | 08.01 | Vărzărești | punct pe hartă (maps.app.goo.gl/X1zoXeXQjF8h2qAA9) | în curând |
  | 09.01 | Horodiște | în curând | în curând |
  | 10.01 | Bărboieni | în curând | în curând |

  Fiecare rând se deschide (`details/summary`) cu data, ora, locul + hartă și telefonul. „Fiecare copil care vine la concert primește **o mică surpriză**” apare în textul de la Concerte și pe rândul de deasupra benzii.
- **Program:** nota „Câteva dintre piesele noastre.” + 7 piese alese de utilizator (sursa repertoriului: `~/Desktop/lumina-site/v3/content/program.json`); sub listă, separat: linie fină cu fulg, „Povestea Nașterii lui Isus”, „cu invitați speciali” italic.

## Design: G2 (Netherlands Bach Society, varianta de iarnă)
- **Hero** (100svh; pe telefon ≤600 px: 100svh − 132 px, min 470 px, ca banda să intre în primul ecran): noapte `#111B2E`, film în dreapta (nu pe toată lățimea), raze stelare, ninsoare rară, titlu cu majuscule groase, buton crem „Vezi calendarul →” (inel auriu discret), buton „Ascultă-ne”.
- **Banda** înclinată −2° sub hero: „Lansăm ediția a III-a”, noapte, majuscule albe / contur gheață și roșu; deasupra ei un rând mic care circulă invers (CĂLĂRAȘI · 27 DECEMBRIE · ORA 16:00 · o mică surpriză pentru fiecare copil, 90 s).
- **Pagina:** alb-zăpadă `#F5F1EA`, coloană de etichete în stânga cu linie de gheață, cartonașe din sticlă înghețată peste fotografii.
- **Culori:** auriu atenuat `--gold #BCA683` / `--gold2 #E4D8C2`, gheață `#B7CFE0` / `--ice2`, oțel `#2F5878`, roșu `--red #D8434E` (doar accente mici).
- **Secțiuni:** hero, bandă, despre, concerte, misiune, program, galerie (carusel), contact.
- **Galeria „De la repetiții”:** carusel cu 8 poze, alunecă singur, pauză la hover/atingere/focus, săgeți, drag, swipe, buclă (set dublat cu `aria-hidden`), static la reduced-motion. Orice poză (galerie + cartonașe) se deschide mărită la tap (lightbox: săgeți/swipe în galerie, Esc/fundal/swipe în jos închid; drag-ul nu deschide).

## Gustul clientului (învățat din respingeri)
- Mult auriu „îmbătrânește” site-ul: auriul doar ca nuanță discretă.
- Respinse pe LP (2026-12-21): blocul static Călărași + „Intrare liberă” + butoanele „Cum ajung”/„Adaugă în calendar” în hero; saltul instant la Concerte și linia-indiciu de derulare (backup cu ele: `_video/index.before-bloc-calarasi.html` + varianta din istoric).
- Respinse pe LP: film pe toată lățimea hero-ului, încetinire (slow motion), alb-negru, cardul de sticlă cu Călărași în hero, rândul Călărași deasupra titlului, cifra „III” aurie uriașă, butonul roșu plin, butonul alb, fâșia albastră cu surpriza, blocul „Povestea” cu linie roșie.
- Vrea „wow” dar curat: o idee puternică, nu decor adăugat. Când o direcție e respinsă de două ori, propune 2–3 direcții radical diferite, nu variații.
- Montaj video: doar filmări orizontale în original, fără același unghi la rând, viteză normală, look Kodak ~80%, stabilizare fără margini goale. Timpii vin ca intervale m:ss.

## Structura fișierelor
- `index.html` — pagina. `CNAME` — domeniul. `README.md`, `LICENSE` (MIT, cod), `NOTICE` (foto/video nu sunt MIT), `docs/screenshots/`.
- `img/` — fotografii (sursa: Drive 1MXzCwBbK6OdLvc3f-Z5lmYJ9Zs4Pj5sK, Nikon + cadre din clipuri); în HTML au `?v=5`, galeria `?v=6`.

  | Fișier | Ce arată |
  |---|---|
  | `cor-repetitie` | corul și ansamblul pe scenă, plan larg (cartonașul 1) |
  | `pian-voci` | partitura „Din Scriptură cunoaștem” (Repertoriul) |
  | `copii` | dirijorul din lateral cu ansamblul și corul (cartonașul 3) |
  | `scena` | mâna contrabasistului pe corzi (Invitați-ne) |
  | `cor-dirijor`, `pian` (= violoncelista), `cor-aproape` (solistă cu microfon) | foto în pagină |
  | `g-ansamblu`, `g-pian`, `g-copii`, `g-flaut`, `g-viori` | carusel |
  | `dirijor`, `foi` | vechi, nefolosite |
- `video/` — hero: buclă de 53,9 s, mută, din cele 10 fragmente alese de utilizator (repetiția din 12.12, IMG_9683/84), stabilizată, look Kodak, topire de 1 s la buclă. `hero-3x2` = desktop 1280×720, `hero-9x16` = mobil 540×960; MP4 + WebM + poster JPEG. `ascultane.m4a` = cântarea întreagă cu reverb de capelă (2:53), pornită de „Ascultă-ne” (fade-in 1,2 s).
- Nepublicate (în `.gitignore`):
  - `_video/` — backup-uri `index.before-*.html`, montaje (`Lumina-cantare-final-1x.mp4` = varianta aprobată, viteză normală; `Lumina-cantare-final.mp4` = 0,5×), `og/`, `poster-fb/`, poze vechi. Are ~730 MB; montajele intermediare v2–v4 și `repetitie-60s.mp4` au fost mutate în Coșul de gunoi pe 2026-12-15.
  - `_drive/` — `ids.tsv` (139 nume → ID Drive, folderul 1fC7Y0b02-w5Xp4PQZnWkmFfEXYGlJc12, NEF ~30 MB), previzualizare `https://drive.google.com/thumbnail?id=<ID>&sz=w2000`, `t/`, `big/`, `sheet.html`.
  - `_analytics/` — vezi mai jos.
- Referințe de design: `~/Desktop/lumina-site/referinte-coruri/jpg/` (G2 pornește de la `bachsociety.jpg`).

## Infrastructură
- **Domeniu** `luminasaaratat.md` (nic.md, expiră 2027-12-14). DNS la Cloudflare Free (danica/houston.ns.cloudflare.com): 4 A 185.199.108–111.153 + CNAME www, DNS only. GitHub Pages cu HTTPS obligatoriu; github.io redirecționează spre domeniu.
- **Analytics** (pornesc doar pe luminasaaratat.md): Umami Cloud Hobby UE, website ID 4fd5a378-64b2-4dc2-95b8-6e65e2a1eb23; Microsoft Clarity proiect ztfp4pj0me. Evenimente: Ascultă-ne (pornit/oprit), Telefon (număr, loc), Hartă (oraș), Concert deschis (oraș), Meniu (spre), Derulare 25/50/75/100%, Poză mărită (loc: galerie/cartonas, poza).
- **Dashboard statistici:** https://claude.ai/artifact/3nDAtzqMjHT6mghPpES4qY (slug 16823f54-bdcf-4216-9eec-23c851e53303). `_analytics/fetch.py` citește Umami (link de partajare, antet `x-umami-share-context: 1`, gateway-eu) și Clarity Data Export (cheia în `~/.config/lumina/clarity-token`, max 4 citiri/zi) → 8 CSV-uri; sarcina programată `lumina-dashboard-refresh` (zilnic 8:00) le încarcă. „Actualizează dashboardul” = rulezi pașii acelei sarcini.
- Artifactul vechi de previzualizare (Nh1Gq4ZPzfcVoHQ176houW) e depășit: sursa de adevăr e site-ul live.

## Materiale de promovare
- Orice afiș, postare, banner sau pliant se face cu skill-ul **design-afise** (`~/.claude/skills/design-afise/`): proces cu 3 direcții, autocritică, randare `tools/render.sh`, gustul utilizatorului în `references/gust.md` (actualizat după fiecare verdict).
- Galeria de referință cu 100 de afișe (Dribbble): http://localhost:8791/_video/referinte-afise/ — utilizatorul bifează ce-i place; alegerea intră în `gust.md`.
- Afișe Facebook Călărași 1080×1350 (randate 2× din HTML cu Chrome headless) în `_video/poster-fb/`. v1–v4 respinse. Ultimele: direcțiile A (noapte + lumini calde, „27” mare), B (roșu-vișiniu, Playfair, foto în cerc), C (crem modern, „27” uriaș, foto tăiat oblic, sticker „Surpriză”) → `~/Downloads/Poster_Calarasi_{A,B,C}.jpg`. **Așteaptă alegerea.**

## Ce urmează
1. Afișe pentru celelalte orașe/postări: pornesc de la biletul B2 (coperta Călărași aprobată).
2. Orele și sălile care lipsesc (Sipoteni, Vărzărești, Horodiște, Bărboieni).
3. SEO: JSON-LD `MusicEvent` pentru fiecare concert, favicon, `sitemap.xml`, `robots.txt`.
4. Imagini AVIF/WebP + `srcset`; audit Lighthouse pe mobil.
5. README actualizat (încă spune „placeholders” și 0,7×).
6. Versiunea în rusă.

## Jurnal
- 12-07: ales modelul G2 dintre machetele A–I; proiectul mutat aici.
- 12-08: primul film în hero; textele din Claude Doc ApB2NYQLGEnXgEywWB24qR aplicate.
- 12-13/14: montaje v2–v4, apoi videoclipul final (10 fragmente, stabilizat, Kodak); hero nou cu buclă + „Ascultă-ne” (df1eaff).
- 12-14: poze noi, concerte reale, carusel, telefoane reale, „ansamblu de cameră”, SEO/OG, domeniul luminasaaratat.md, banda „ediția a III-a”, auriu atenuat.
- 12-15: analytics + dashboard; redactări de text (a03b0bf); „Vezi calendarul”, program scurt, banda în primul ecran pe telefon (29e30e1); surpriza în text și pe bandă (8b733d0). Totul e publicat; afișe A/B/C așteaptă alegerea.
- 12-15: CLAUDE.md restructurat (jurnalul comprimat, reguli, gust, infrastructură).
- 12-15: coperta de eveniment FB Călărași APROBATĂ: biletul ștampilat `_video/banner-fb/B2-0838.html` (1920×1010, randat 2×; cadru 4K din clipul Drive DSC_0838 la 2,6 s) → `~/Downloads/FINAL_Coperta_Eveniment_FB_Lumina_Calarasi.jpg`. Respinse pe drum: coperta noapte+foto cu gradient, postarea 4:5 cu gradient, coperta curată „basic”, direcțiile A (scenă) și C (litere). Apoi biletul mărit ×1,1, înclinat −4°, fără „Bilet” în etichetă. Evenimentul FB publicat de utilizator (text redactat de el): facebook.com/events/3788072961348223 (organizator Olari Andrei, public). Linkul din descriere are UTM: `?utm_source=facebook&utm_medium=event&utm_campaign=calarasi-27dec` (vizitele apar în Umami la UTM\/Campanii). Convenție UTM pentru alte orașe: `utm_campaign=<oras>-<zi><luna>`. Coperta evenimentului înlocuită cu varianta de iarnă `_video/banner-fb/B3-iarna-2.html` (ninsoare + zăpadă organică pe bilet) — aceasta e coperta live. Postarea FB 1080×1350 aprobată: `_video/banner-fb/postare-iarna-dreapta.html` (bilet drept, raze calde din spate, ștampila în cotor); copii pe Desktop (`Postare_FB_Lumina_Calarasi.jpg`, `Coperta_Eveniment_FB_Lumina_Calarasi.jpg`). Postarea pregătită în Chrome pe profilul Olari Andrei (public, link eveniment + site cu `utm_medium=post`), NEPUBLICATĂ: publică utilizatorul.
- 2026-12-15: galeria — caruselul întins pe toată lățimea ecranului (simetric), săgețile aliniate cu coloana. Backup `_video/index.before-carusel-centrat.html`. Publicat (ecd9728).
- 2026-12-16: hero pe mobil (≤700 px) — filmul 120% lățime, ancorat în dreapta, ca să se vadă flautista. Backup `_video/index.before-hero-flaut-mobil.html`. Publicat (fd6e211).
- 2026-12-17: bilet-pliant de tipar Călărași: `_video/bilet-pliant/bilet-A4.html` → PDF A4 (5 bilete 190×55 mm, linii + semne de tăiere), QR spre `?utm_source=pliant&utm_medium=print&utm_campaign=calarasi-27dec` (decodat 5/5 la 150 și 300 dpi), mockup; copie `~/Desktop/Bilet_Pliant_Lumina_Calarasi_A4.pdf`. Verdictul așteaptă. Nepublicat (nu ține de site).
- 2026-12-17: bilet-pliant v2: textul pus pe o grilă aerisită pe 3 coloane (CE / INFO / CÂND-UNDE), backup `bilet-A4.v1.html`; QR 5/5, text ≥ 4,6 mm de tăietură. Verdictul așteaptă.
- 2026-12-17: bilet-pliant v3 `bilet-A4-v3.html`: QR înlocuit cu cod de bare vertical pe marginea cotorului (decorativ, Code 128 „27122026”); v2 păstrată. Copii pe Desktop `…_A4_cod-bare.pdf` + mockup. Verdictul așteaptă.
- 2026-12-17: bilet-pliant v4 `bilet-A4-v4.html` = cod de bare + QR 20 mm (5/5 la 150 și 300 dpi); copii pe Desktop `…_A4_cod-bare-QR.pdf` + mockup. v2/v3 păstrate. Verdictul așteaptă.
- 2026-12-17: PDF-uri de tipar pe toată foaia: `tipar-A.pdf` (QR jos) și `tipar-B.pdf` (QR sus), 5 bilete 210×59,4 mm, fond alb; QR 5/5, text ≥ 5 mm de tăietură. Mockupuri `mockup-foaie-*`, `mockup-bilete-*`, pagina `prezentare.html`. Copii pe Desktop `Bilet_Pliant_Lumina_Calarasi_TIPAR_{A_QR-jos,B_QR-sus}.pdf`. Alegerea A/B așteaptă.
- 2026-12-17: tipar A/B: poza refăcută (`foto-tipar.jpg`, rândul de sus al copiilor întreg); PDF-uri, mockupuri și copiile de pe Desktop actualizate; QR 5/5.
- 2026-12-17: bilet-pliant APROBAT: varianta A (`_video/bilet-pliant/tipar-A.html`, QR jos + cod de bare) → `~/Desktop/FINAL_Bilet_Pliant_Lumina_Calarasi_A4.pdf`.
- 2026-12-17: bilet FINAL: perforația cu puncte mai rare și mai închise (backup `tipar-A.before-punctat.html`); FINAL de pe Desktop actualizat, QR 5/5.
- 2026-12-17: afiș A3 Călărași `_video/afis-a3/afis-A3.html` → PDF A3 (fond de noapte până la margine, QR 33 mm cu `utm_source=afis&utm_medium=outdoor&utm_campaign=calarasi-27dec`, decodat), mockupuri; copii pe Desktop `Afis_A3_Lumina_Calarasi.pdf` + mockup. Verdictul așteaptă.
- 2026-12-17: afiș A3 v2: poza „toată scena” (`afis-a3/foto-scena.jpg`, podium retușat, mai luminoasă); backup `afis-A3.v1-foto-aproape.html`; PDF + mockupuri + copia de pe Desktop actualizate, QR citit. Verdictul așteaptă.
- 2026-12-17: afiș A3: site-ul scos (rămâne în QR), telefonul mai mare; backup `afis-A3.before-fara-site.html`; PDF + copia de pe Desktop actualizate.
- 2026-12-17: afiș A3 reorganizat cu ștampila „Intrare liberă” mare (~4×) sub perforație; data + QR deasupra; PDF 1 pagină A3, QR citit la 100–300 dpi; copia de pe Desktop actualizată. Verdictul așteaptă.
- 2026-12-17: afiș A3: „încearcă ștampila mai sus sau încă 2 versiuni”. Variante `var-stampila-sus.html` (deasupra detaliilor), `var-stampila-cotor.html` (pe cotor lângă dată), `var-stampila-jos.html` (= actuala); pagina `afis-a3/alegere-stampila.html`. Alegerea așteaptă.
- 2026-12-17: afiș A3 = varianta 2 (ștampila pe cotor) rafinată: tipografie curată pe cotor, ștampila −11°; PDF 1 pagină A3, QR citit la 100–300 dpi; copia de pe Desktop actualizată. Verdictul așteaptă.
- 2026-12-17: afiș A3: poza centrată pe dirijor și mai luminoasă (`afis-a3/foto-scena-centrat.jpg`); PDF + copia de pe Desktop actualizate, QR citit.
- 2026-12-17: afiș A3 APROBAT. PDF de tipar cu bleed 3 mm `afis-a3/afis-A3-tipar.pdf` (303×426 mm, 4 MB, QR citit) → `~/Desktop/Afis_A3_Lumina_Calarasi_TIPAR.pdf`, trimis pe Telegram lui O.Andrei (Olari Andrei) la 15:02.
- 2026-12-18: bilet-pliant A și B: „Concert de Crăciun” → „Concert de Nașterea Domnului” (Great Vibes, ș cu virgulă verificat); backup `tipar-*.before-nasterea.html`; PDF-uri, mockupuri și FINAL de pe Desktop actualizate. Afișul A3 (deja trimis la tipar) are încă „Concert de Crăciun”.
- 2026-12-18: bilet-pliant: textul înapoi la „Concert de Crăciun” (Nașterea Domnului anulat); poza biletului mai luminoasă (`foto-tipar-lum.jpg`, +15%, 0% ars); FINAL de pe Desktop actualizat.
- 2026-12-18 16:09: FINAL bilet (Concert de Crăciun, poza mai luminoasă) retrimis Annei Slobozian pe Telegram.
- 2026-12-21: din Clarity: ora 16:00 la Sipoteni + lightbox pentru poze (eveniment `Poză mărită`). Încercate și RESPINSE: saltul instant „Vezi calendarul”, linia-indiciu de derulare, blocul Călărași cu „Intrare liberă” + butoane + titlu nou (brief reclamă FB). Backup-uri `_video/index.before-lightbox-salt.html`, `index.before-bloc-calarasi.html`. Publicat.
