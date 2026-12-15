# Lumina s-a arătat · landing page

Acesta e site-ul de prezentare al turneului de Crăciun „Lumina s-a arătat” (decembrie 2026), cu un cor de copii și un ansamblu de cameră.

Pagina spune cine suntem, ce misiune avem, unde și când sunt concertele, ce e în program, și ne arată în fotografii și film. Limba este româna; mai târziu se adaugă și rusa.

Site-ul de partituri al orchestranților e un proiect separat, în `~/Desktop/lumina-site`. Nu îl atinge de aici.

## Reguli de lucru (obligatorii)
1. **Logic.** Înțelege cererea, citește doar ce trebuie, decide, apoi execută. Nu reface ce s-a stabilit deja. Dacă ceva e neclar, pune o singură întrebare scurtă.
2. **Econom.**
   - Fă puține apeluri de tool, cu edituri țintite (Edit sau sed), nu rescrie fișiere întregi.
   - Fără subagenți și fără sesiuni noi dacă nu le cere utilizatorul.
   - Folosește capturi de ecran la scară mică și verifică textul cu JS sau `read_page`.
3. **Soluții web bune, fără framework-uri** cât timp pagina rămâne una singură: HTML semantic, CSS modern și JS mic, fără dependențe.
   - Imagini: AVIF sau WebP cu fallback JPEG, `srcset` și `sizes`, `loading="lazy"` sub fold, dimensiuni explicite.
   - Fonturi: `preconnect`, `display=swap`, maximum două familii.
   - Accesibilitate: contrast AA, `focus-visible`, `alt`, `aria` la meniu; `prefers-reduced-motion` oprește ninsoarea, razele și animațiile.
   - SEO: `title` și `description`, Open Graph cu imagine, JSON-LD `MusicEvent` pentru fiecare concert, `lang`.
   - Performanță: țintă Lighthouse ≥ 90 pe mobil; filmul are poster și se încarcă după prima pictură.
4. **Verifică înainte să spui „gata”.**
   - Configurația `lumina-lp` din `.claude/launch.json` servește pagina la http://localhost:8791.
   - Verifică la 1440 și la 375 px: fără derulare orizontală (`scrollWidth == clientWidth`), fără erori în consolă, titlurile încap în pagină.
   - La final resetează viewport-ul la desktop.
5. **Reguli de conținut (de la utilizator):**
   - Stil nobil, elegant, contemporan, de iarnă.
   - **Fără cifre sau statistici.**
   - **La contact apar doar numere de telefon.**
   - Spunem **„ansamblu de cameră”**, niciodată „orchestră”.
   - Datele și telefoanele sunt reale (din 14.12); programul rămâne marcat „de exemplu” până vine cel real.
6. **Tipografie.**
   - „s-a arătat” nu se rupe niciodată la cratimă (`white-space: nowrap`).
   - Orice font nou se testează cu ă â î ș ț, și la majuscule.
   - Nu folosi Cormorant: are circumflexul desprins pe â și î.
7. **Memorie.** La finalul fiecărei etape actualizează secțiunea „Progres” de mai jos, cu data și o singură linie.
8. Nu face commit sau deploy fără acordul utilizatorului.

## Structura
- `index.html` este pagina (modelul G2), cu tot CSS-ul și JS-ul în interior.
- `img/` conține fotografiile (din 14.12: mapa Drive 1MXzCwBbK6OdLvc3f-Z5lmYJ9Zs4Pj5sK — poze Nikon + cadre din clipuri). În HTML au `?v=5` (galeria `?v=6`) ca browserele să nu țină pozele vechi. Pozele vechi: `_video/img-vechi/`.

  | Fișier | Ce arată | Sursa |
  |---|---|---|
  | `cor-repetitie` | corul și orchestra pe scenă, plan larg de sus (cartonașul 1) | Z62_0822.NEF |
  | `pian-voci` | partitura de pian „Din Scriptură cunoaștem” (Repertoriul) | captură trimisă de utilizator |
  | `copii` | dirijorul din lateral cu orchestra și corul (cartonașul 3) | ~/Downloads/IMG_1207.HEIC |
  | `scena` | mâna contrabasistului pe corzi (Invitați-ne) | cadru 4K din IMG_9684.MOV la 16,03 s |
  | `cor-dirijor` | dirijorul, din față (galerie) | cadru din DSC_0861.MP4 |
  | `pian` | violoncelista (galerie; numele fișierului a rămas) | cadru din DSC_0891.MP4 |
  | `cor-aproape` | o solistă a corului cu microfon (galerie) | DSC_0867.JPG |
  | `g-ansamblu`, `g-pian`, `g-copii`, `g-flaut`, `g-viori` | carusel: tot ansamblul (IMG_1214), pian (DSC_0856), corul de copii (IMG_1166), flautul (cadru 4K IMG_9684 la 39,87 s), viorile (DSC_0879) | Drive + Descărcări |
  | `g-soliste`, `g-orchestra` | scoase din galerie la cerere, nefolosite | — |
  | `dirijor`, `foi` | vechi, nefolosite | — |
- `video/` conține filmul din hero: buclă de 53,9 s, fără sunet, la viteză normală, din cele 10 fragmente alese de utilizator din cântarea de la repetiția din 12.12 (IMG_9683/84), stabilizate, look Kodak; trecerea sfârșit→început e o topire de 1 s.
  - `hero-3x2` = desktop 1280×720 (numele vechi a rămas), `hero-9x16` = mobil 540×960 (decupaj central). MP4 + WebM + poster JPEG.
  - `ascultane.m4a` = cântarea întreagă cu reverb de capelă (2:53, AAC 128k), pornită de butonul „Ascultă-ne” din hero, independent de film (fade-in 1,2 s, „Pauză” oprește).
  - Fișierele vechi (montajul din 14.11, cantare-*) sunt în `_video/vechi/`. Montajele mari (`Lumina-cantare-final*.mp4`) sunt în `_video/`.
- `_drive/` e folderul de lucru și nu se publică.
  - `ids.tsv` mapează 139 de nume de fișiere la ID-uri din Drive. Folderul sursă este https://drive.google.com/drive/folders/1fC7Y0b02-w5Xp4PQZnWkmFfEXYGlJc12, cu fișiere NEF RAW de circa 30 MB.
  - Pentru o previzualizare folosește `https://drive.google.com/thumbnail?id=<ID>&sz=w2000`.
  - Mai conține `t/` (miniaturi), `big/` (candidate mari) și `sheet.html` (planșa de contact).
- Referințele de design, adică capturile site-urilor de coruri, sunt în `~/Desktop/lumina-site/referinte-coruri/jpg/`. G2 pornește de la `bachsociety.jpg`.

## Designul ales: G2 (stil Netherlands Bach Society, varianta de iarnă)
- **Hero:** noapte `#111B2E`, film nuanțat rece, raze de lumină stelară, ninsoare rară, titlu cu majuscule groase și o etichetă argintiu-gheață cu datele.
- **Pagina:** fundal alb-zăpadă `#F5F1EA`, o coloană de etichete în stânga cu linie de gheață, cartonașe din sticlă înghețată care încalecă fotografia.
- **Accente:** auriu-șampanie `#C9A465`, gheață `#B7CFE0`, butoane oțel `#2F5878`.
- **Font:** Red Hat Display.
- **Ordinea secțiunilor:** hero (film), despre, concerte, misiune, program, galerie, contact.
- **Publicat** (privat, pentru previzualizare): https://claude.ai/artifact/Nh1Gq4ZPzfcVoHQ176houW

## Roadmap
1. **Conținut real**
   - De la utilizator: datele, sălile și orele concertelor; programul exact; textul „despre noi”; telefoanele; logo-ul, dacă există.
   - Versiunea în rusă.
2. **Film pentru hero**
   - Montajul de la repetiții, 20–40 s, fără sunet, în buclă.
   - Export MP4 H.264 și WebM, maximum 1080p și sub 6 MB, cu poster AVIF.
   - Pe telefon se folosește posterul dacă e activat economisirea datelor.
3. **Fotografii finale**
   - Selecția din Drive, export din NEF în AVIF/WebP/JPEG la 3 lățimi.
   - Galerie mai bogată.
4. **Finisare design:** micro-interacțiuni, stări hover și focus, verificare pe iPhone și Android reale.
5. **SEO și distribuire:** Open Graph, JSON-LD pentru concerte, favicon, `sitemap`, `robots`.
6. **Deploy**
   - Recomandat: GitHub Pages sau Cloudflare Pages, gratuit, cu HTTPS.
   - Domeniul se decide împreună cu utilizatorul.
   - Opțional: link încrucișat cu site-ul de partituri.
7. **După lansare:** analytics simplu, fără cookie-uri (de exemplu Cloudflare Web Analytics), și audit Lighthouse.

## Progres
- 2026-12-07:
  - Au fost machete A–I în stilurile coruri clasice de referință, apoi variantele D2, D3, E2, G2 și H2.
  - **Ales G2.** Celelalte au fost șterse.
  - Proiectul a fost mutat în acest folder.
- 2026-12-08: filmul din hero e gata (roadmap 2): montaj desktop 3:2 și mobil 9:16, doar cor și dirijor, pornește după încărcare, viteză 0,7×; publicat în artifact.
- 2026-12-08 (seara): textele redactate de utilizator în Claude Doc https://claude.ai/artifact/ApB2NYQLGEnXgEywWB24qR aplicate în index.html (backup `_video/index.before-texte.html`) și publicate în artifact.
- 2026-12-13: cântarea integrală (IMG_9683+9684 din ~/Downloads, 12.12) unită cu topire 0,3 s la 0:45, reverb de capelă (IR sintetic 2,3 s, ~−10 dB), −16 LUFS → `video/cantare-1080.mp4|webm`, `cantare-720.mp4`, poster; master în scratchpad. De decis: hero mut + „Ascultă” sau secțiune video; compresie (127 MB e prea mult).
- 2026-12-13 (seara): montaj v2 `_video/montaj-v2.mp4` — stabilizat din 4K (OpenCV, scratchpad stab.py), reverb mai mult (2,8 s, wet 0,42), fragmentele păstrate de utilizator + acoperiri mute din IMG_9680–9692 (fără 9679 strâmb, 9691 selfie). Așteaptă feedback; exporturile LP după aprobare.
- 2026-12-14: montaj v3 `_video/montaj-v3-kodak80.mp4` — look „Film Kodak” la 80% (comparația look-urilor în `_video/looks/`), clipurile verticale decupate corect în 16:9 (nu mai sunt turtite). Așteaptă feedback.
- 2026-12-14: montaj v4 `_video/montaj-v4-kodak80.mp4` — stabilizare mai puternică (cântarea: zoom 1,25 din 4K, netezire ~2,5 s; acoperiri: ~1 s, limitare moale la margine), Kodak 80%. Așteaptă feedback.
- 2026-12-14: utilizatorul renunță la filmul integral; nou: `_video/repetitie-60s.mp4` — buclă de 60 s DOAR din filmări orizontale în original (IMG_9682/83/84/85), pe finalul cântării (1:48–2:49 din mixul cu reverb), tăieturi pe ritm, Kodak 80%, intrare/ieșire în negru. Planurile cu corul care cântă sunt sincronizate cu sunetul. Așteaptă feedback.
- 2026-12-14: **videoclip final** `_video/Lumina-cantare-final.mp4` (2:53, 179 MB): toată cântarea, imagine DOAR din cele 10 fragmente alese de utilizator (0:00–0:11, 0:19–0:25, 0:56–1:00, 0:29–0:35, 1:22–1:26, 1:10–1:15, 1:30–1:33, 1:35–1:42, 1:50–1:57, 2:12–2:16), încetinite 0,5× (sursa 60 fps), 26 de planuri fără unghiuri repetate alături, stabilizare foarte tare (zoom 1,35 din 4K), Kodak intens + strălucire fină, reverb 3,2 s. Exporturile web — după aprobare.
- 2026-12-14: la cererea utilizatorului (fără încetinire) → `_video/Lumina-cantare-final-1x.mp4`: aceleași fragmente la viteză normală, 52 de planuri, același fragment revine după ≥13 s, același plan după ≥30 s. Varianta 0,5× rămâne `Lumina-cantare-final.mp4`.
- 2026-12-14: corectat bug de stabilizare (margini în oglindă: limita de decupare era calculată greșit) → fragmente restabilizate, verificare automată 0 cadre cu margine goală, `Lumina-cantare-final-1x.mp4` refăcut.
- 2026-12-14: scoase la cerere momentele 0:23,9–0:25 și 2:15–2:16 din fragmente (peste tot); `Lumina-cantare-final-1x.mp4` refăcut (54 planuri). Config montaj: scratchpad plan_1x.py.
- 2026-12-14: hero nou — bucla din fragmente + buton „Ascultă-ne” cu audio separat; filmul nu mai e alb-negru și nici încetinit (CSS: filtru doar brightness .9, nuanța de noapte soft-light .35). Verificat la 1440 și 375 px. Backup `_video/index.before-ascultane.html`. Artifactul NU e republicat încă.
- 2026-12-14: hero pe toată înălțimea ecranului (100svh); varianta cu film pe toată lățimea RESPINSĂ (rămâne filmul în dreapta). Text hero redesenat: eticheta „Turneu de Crăciun” cu linie aurie, LUMINA 900 foarte mare, „S-A ARĂTAT” subțire, spațiat, auriu, aliniat la lățimea lui LUMINA, subtitlu fără majuscule, butoane mai mari. Backup `_video/index.before-hero-text.html`. Nepublicat încă.
- 2026-12-14: anulate schimbările de hero (rămâne versiunea live df1eaff); pozele înlocuite cu cele noi din Drive (vezi tabelul). Nepublicat încă.
- 2026-12-14: concertele reale: Sipoteni 26.12, Călărași 27.12 ora 16:00, Vărzărești 8.01, Horodiște 9.01, Bărboieni 10.01 (orele celorlalte și sălile = „în curând”). Fiecare rând se deschide (details/summary) cu data, ora, locația + link hartă, telefon (încă de exemplu). Backup `_video/index.before-concerte.html`. Nepublicat.
- 2026-12-14: galeria „De la repetiții” are 9 poze (3×3 pe desktop, 2 coloane pe telefon, ultima pe toată lățimea). Nepublicat.
- 2026-12-14: galeria e acum carusel: 8 poze (ansamblul primul, fără soliste/orchestră, + flautul), alunecă singur încet, se oprește la hover/atingere/focus, săgeți ← →, tragere cu mouse-ul, swipe, buclă fără capăt (setul e dublat, copia aria-hidden), static la reduced-motion; se întinde până la marginea dreaptă (html,body overflow-x:clip). Backup `_video/index.before-carusel.html`. Nepublicat.
- 2026-12-14: scos rândul de sus din hero (RO|RU, Despre noi, Contact); meniul aliniat cu logo-ul. **Publicat** pe GitHub Pages (commit-uri 05d80c5 + cb3eb15): poze noi, concerte reale, carusel, fără rândul de sus. Rămân de primit: orele și sălile, telefonul real.
- 2026-12-14: locații: Sipoteni = Biserica Creștină Evanghelică Baptistă (maps.app.goo.gl/ZixfKfWYvopzWpYKA), Călărași = Casa de Cultură (maps.app.goo.gl/3uBCNJ6KiNC4hiUM7), Vărzărești = punct pe hartă (maps.app.goo.gl/X1zoXeXQjF8h2qAA9); Horodiște, Bărboieni = în curând. Galerie: „Câteva clipe de la pregătirile noastre.” Nepublicat.
- 2026-12-14: terminologie: „ansamblu de cameră”, nu „orchestră”, peste tot pe site (cerința utilizatorului). Hero: „Atmosferă cu un cor de copii și ansamblu de cameră”.
- 2026-12-14: telefoane reale: +373 67 445 911 (informații despre concerte, și în detaliile concertelor), +373 61 016 089 (invitații în orașul vostru); mențiunea „de exemplu” scoasă.
- 2026-12-14: domeniu (roadmap 6): toate numele verificate sunt libere; recomandat luminacraciun.org la Porkbun (~7 $ primul an, ~12 $ reînnoire); .md = 450 lei/an la nic.md. Așteaptă alegerea și cumpărarea de către utilizator.
- 2026-12-14: SEO (roadmap 5): meta description, canonical, Open Graph + Twitter card; banner `img/og-banner.jpg` 1200×630 (sursa `_video/og/banner.html`, randat cu Chrome headless). Nepublicat.
- 2026-12-14: **domeniul luminasaaratat.md** (nic.md, 450 lei/an, expiră 2027-12-14; DNS la Cloudflare Free: danica/houston.ns.cloudflare.com, 4 A 185.199.108–111.153 + CNAME www, toate DNS only); GitHub Pages cu CNAME + HTTPS obligatoriu, certificat emis; github.io redirecționează spre domeniu. Publicat (commit-uri bad2a92 + ad87840).
- 2026-12-14: „Lansăm ediția a III-a” = bandă înclinată (−2°) sub hero, noapte + majuscule mari albe / contur gheață, rulează continuu (pauză la hover, oprită la reduced-motion). FĂRĂ auriu: utilizatorul spune că mult auriu îmbătrânește site-ul. Respinse: rândul mic deasupra titlului, cifra „III” aurie uriașă. Backup `_video/index.before-editia3.html`. Nepublicat.
- 2026-12-14: auriul atenuat pe tot site-ul (--gold #BCA683, --gold2 #E4D8C2, eticheta cu datele mai palidă, strălucirea caldă din hero mai slabă). Backup `_video/index.before-aur-atenuat.html`. Nepublicat.
- 2026-12-14: hero — Călărași ca rând de afiș deasupra titlului („— CĂLĂRAȘI / 27 DECEMBRIE, 16:00”, liniuță roșie, duce la #concerte); cardul din sticlă a fost RESPINS. Accent roșu --red #D8434E și pe conturul textului din bandă. Backup `_video/index.before-calarasi.html`. Nepublicat.
- Următorul pas: conținutul real (roadmap 1).
- 2026-12-15: **analytics** (roadmap 7): conturi create cu contul Google principal — Umami Cloud Hobby, regiunea UE, website ID 4fd5a378-64b2-4dc2-95b8-6e65e2a1eb23 (cloud.umami.is/analytics/eu); Microsoft Clarity proiect ztfp4pj0me. Ambele pornesc doar pe luminasaaratat.md (nu pe localhost). Evenimente: Ascultă-ne (pornit/oprit), Telefon (număr, loc), Hartă (oraș), Concert deschis (oraș), Meniu (spre), Derulare 25/50/75/100%. Backup `_video/index.before-analytics.html`. Nepublicat.
- 2026-12-15: rândul Călărași din hero SCOS la cerere (conturul roșu din bandă rămâne).
- 2026-12-15: **dashboard de statistici** https://claude.ai/artifact/3nDAtzqMjHT6mghPpES4qY (tip Data, slug 16823f54-bdcf-4216-9eec-23c851e53303): `_analytics/fetch.py` (ignorat de git) citește Umami prin linkul de partajare din fetch.py (antet x-umami-share-context: 1, gateway-eu) și Clarity Data Export (cheia în ~/.config/lumina/clarity-token, max 4 citiri/zi) → 8 CSV-uri; sarcina programată lumina-dashboard-refresh (zilnic 8:00) le încarcă în dashboard.
- 2026-12-15: redactări de text de la utilizator: subtitlul din hero, „Cine suntem” (copii creștini din raionul Călărași), „Repertoriul”, citatul misiunii („prin vocile copiilor”), cele trei puncte ale misiunii; programul = o singură listă din repertoriul real (lumina-site/v3/content/program.json) + „Povestea Nașterii Domnului, cu invitați speciali”, fără împărțire pe părți. Backup `_video/index.before-redactari.html`. **Publicat** (commit a03b0bf); rubrica „Copiii” lăsată așa la cerere.
- 2026-12-15: butonul din hero „Vezi calendarul →” (fost „26 decembrie – 10 ianuarie”), mai mare, cu inel și umbră aurie, ridicare la hover; rând mic deasupra benzii „Lansăm ediția a III-a” care circulă invers: CĂLĂRAȘI · 27 DECEMBRIE · ORA 16:00; programul: nota „Câteva dintre piesele noastre.” + doar 7 piese alese de utilizator (Immortal, Invisible = melodie galeză tradițională, arr. Paul Thompson). Backup `_video/index.before-calendar.html`. Nepublicat.
- 2026-12-15: butonul „Vezi calendarul” accentuat puternic: roșu plin (--red), alb, majuscule, mai mare, umbră roșie, inel care pulsează discret (oprit la reduced-motion); sub lista programului, separat: bloc „Povestea Nașterii lui Isus · cu invitați speciali” (linie roșie în stânga). Backup `_video/index.before-buton2.html`. Nepublicat.
- 2026-12-15: butonul roșu RESPINS → „Vezi calendarul” alb-zăpadă, text noapte, majuscule, strălucire de gheață + inel de gheață care pulsează discret; blocul separat „Povestea…” RESPINS → acum ultimul rând din lista programului (fulg + titlu oțel, „cu invitați speciali” italic), 4+4 pe coloane. Backup `_video/index.before-buton3.html`. Nepublicat.
- 2026-12-15: butonul alb RESPINS → înapoi la varianta crem „Vezi calendarul →” (inel auriu discret, ridicare la hover). „Povestea Nașterii lui Isus” scoasă din listă și pusă separat sub ea: linie fină cu fulg la mijloc, titlu centrat cu majuscule subțiri oțel, „cu invitați speciali” italic. Backup `_video/index.before-poveste.html`. Nepublicat.
- 2026-12-15: pe telefon (≤600 px) hero = 100svh − 132 px (min 470 px), ca banda „Lansăm ediția a III-a” (cu rândul Călărași) să intre întreagă în primul ecran; verificat 375×812 și 375×667. Desktop neschimbat. Backup `_video/index.before-banda-sus.html`. **Publicat** (commit 29e30e1) împreună cu butonul crem, rândul Călărași, programul scurt și povestea separat.
- 2026-12-15: **poster Facebook Călărași** 1080×1350 (randat 2×): sursa `_video/poster-fb/calarasi.html` (foto cor-repetitie), PNG alături, JPEG în ~/Downloads/Poster_FB_Lumina_Calarasi.jpg.
- 2026-12-15: poster v1 RESPINS („niciun design frumos”) → v2 `_video/poster-fb/calarasi2.html`: solista cu microfonul pe toată lățimea, titlu mare jos-stânga, bandă cu 3 coloane (Călărași · 27 decembrie · 16:00), „Intrare liberă” + contact → ~/Downloads/Poster_FB_Lumina_Calarasi_v2.jpg.
- 2026-12-15: poster v2 RESPINS (vrea elegant, lumină caldă, mesaj clar) → v3 `_video/poster-fb/calarasi3.html`: fond fildeș cu lumină caldă, titlu Playfair Display (Lumina + „s-a arătat” italic auriu-cald), foto ansamblu în arcadă cu stea, Concert de Crăciun · data/ora · Casa de Cultură · Călărași, pastilă roșie „Fiecare copil va primi o mică surpriză”, Intrare liberă + contact → ~/Downloads/Poster_FB_Lumina_Calarasi_v3.jpg.
- 2026-12-15: la Concerte, sub textul introductiv: anunț „O mică surpriză — Anul acesta, fiecare copil care vine la concert primește o mică surpriză.” (fâșie gheață deschisă --ice2, iconiță cadou oțel, simbol #gift). Backup `_video/index.before-surpriza.html`. Nepublicat.
- 2026-12-15: poster v3 RESPINS → v4 `_video/poster-fb/calarasi4.html` în limbajul LP: hero de noapte cu raze calde + cadru din clip (copiii cântând, 20,5 s din Lumina-cantare-final-1x), LUMINA S-A ARĂTAT, val de zăpadă, banda înclinată „Lansăm ediția a III-a” + rândul Călărași, rail „Te așteptăm”, data/ora/locul, cartonaș „Fiecare copil va primi o mică surpriză”, Intrare liberă + contact → ~/Downloads/Poster_FB_Lumina_Calarasi_v4.jpg.
- 2026-12-15: poster v4 RESPINS („nu atrage, arată slab”) → 3 direcții de afiș (cadru 4K IMG_9683 la 33 s, grad cald `warm.jpg`, lumini bokeh): A noapte + lumini calde + „CONCERT DE CRĂCIUN” + 27 mare; B roșu-vișiniu, Playfair, foto în cerc; C crem modern, „27” uriaș, foto tăiat oblic, sticker roșu „Surpriză”. Surse `_video/poster-fb/{A,B,C}.html`, JPEG în ~/Downloads/Poster_Calarasi_{A,B,C}.jpg. Așteaptă alegerea.
- 2026-12-15: fâșia albastră cu surpriza RESPINSĂ („nu e frumos”) → surpriza integrată în textul de la Concerte („…primește și **o mică surpriză** 🎁”, oțel, iconiță cadou) + în rândul mic de deasupra benzii: „O mică surpriză pentru fiecare copil” (rândul încetinit la 90 s). Backup `_video/index.before-surpriza2.html`. **Publicat.**
