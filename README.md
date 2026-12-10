# Lumina s-a arătat — landing page

**Live:** https://beniaminsloboziansaibeli.github.io/lumina-lp/

<p>
  <img src="docs/screenshots/desktop.webp" alt="Desktop hero: night-blue film of the children's choir on stage with light snowfall, the title “Lumina s-a arătat” and a gold date label, 26 December – 10 January" width="74%">
  <img src="docs/screenshots/mobile.webp" alt="The same hero on a phone, using the vertical 9:16 cut of the film and a hamburger menu" width="22%">
</p>

Landing page for **“Lumina s-a arătat”** (“The Light Has Appeared”), a Christmas concert tour in December 2026 by a children's choir and a chamber orchestra. The page tells who we are, what our mission is, where and when the concerts take place and what is on the programme, with photos and an opening film from the rehearsals.

Work in progress: concert details and contact numbers are still placeholders; a Russian version is planned.

## Design
- **Hero:** a night-blue scene (`#111B2E`) with a cold-tinted film of the choir, starlight rays and light snowfall, bold uppercase title and an ice-silver date label
- **Page:** snow-white background (`#F5F1EA`), a left column of labels with an ice line, frosted-glass cards overlapping the photos
- **Accents:** champagne gold `#C9A465`, ice blue `#B7CFE0`, steel-blue buttons `#2F5878`; typeface Red Hat Display
- **Sections:** hero film, about, concerts, mission, programme, gallery, contact

## Hero film
Edited from rehearsal footage: a 3:2 cut for desktop and a 9:16 cut for phones, silent loop, played at 0.7× speed, exported as MP4 (H.264) and WebM with AVIF/JPEG posters, all under 6 MB. It starts only after the page has loaded.

## Run locally
```bash
python3 -m http.server 8791
```
Then open http://localhost:8791.

**Stack:** HTML · CSS · JavaScript · HTML5 video (ffmpeg) · AVIF/WebP

## License

Code: MIT, see [LICENSE](LICENSE). See [NOTICE](NOTICE) for the photos and video, which are not covered.
