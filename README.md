# dimaAEP – Professional Portfolio

Responsiv one-page portfolio for Dima, Video Editor med speciale i Adobe After Effects. Siden præsenterer tre videoprojekter, kompetencer og samarbejdsprocessen som del af 1. semestereksamen på multimediedesigneruddannelsen ved Zealand.

Siden bruger HTML5 og CSS med Grid, Flexbox og lokale WOFF2-fonte. Accordions, ankerlinks og formularvalidering virker uden JavaScript.

## Filstruktur

```text
index.html
css/
  style.css
assets/
  fonts/    Inter, DM Sans og fontlicenser
  icons/    Statusindikator fra Figma
  images/   Hero, logo, favicon, profilbillede og projekthumbnails
README.md
AGENTS.md
.gitignore
```

## Lokal åbning og upload

Åbn `index.html` direkte i en browser. Du kan også køre `python3 -m http.server 8000` fra projektmappen og åbne `http://localhost:8000`.

Ved manuel upload til Simply.com skal `index.html`, `css/` og `assets/` ligge direkte i webroden `public_html/`. Bevar stierne, og åbn domænet efter upload for at kontrollere siden. [Simply.coms vejledning om filplacering](https://www.simply.com/en/support/faq/general/32-file-location/)

## Videoer og kontaktformular

De tre videoer ligger på Google Drev og åbnes i nye faner fra projekternes thumbnails. Adgangen afhænger af delingsindstillingerne for hver fil. Afspilningen blev kontrolleret i en browserprofil uden Google-login.

Kontaktformularen validerer med browserens egne fejlbeskeder. Den bruger `method="dialog"` uden et omgivende dialogelement, så browseren afslutter efter validering uden afsendelse eller navigation. Indtastninger bliver stående i felterne uden kvittering. Siden gemmer ingen formularoplysninger. [HTML-standarden for formularbehandling](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#form-submission-algorithm)

## Kontrol og kendte begrænsninger

- Visuelt sammenholdt med Figma ved 1440 og 402 px. Brave testet ved 15 bredder fra 320 til 1920 px og ved 100 %, 200 % og 400 % browserzoom uden vandret rulning.
- Testet i Brave med direkte filåbning og lokal HTTP. Kontrolleret tastaturrækkefølge, synligt fokus, begge CTA'er med reduceret bevægelse, hover, alle 15 accordions og formularen med og uden JavaScript. Kontrolleret HTML, billed- og fontstier samt konsolfejl.
- Lighthouse 13.8.0 målte 100/100 i Performance, Accessibility, Best Practices og SEO på både mobil og desktop via lokal HTTP.
- Desktop-heroens overskrift er enkelte steder målt til ca. 2,6:1 mod billedet ved 1440 px. AA-målet er 3:1 for stor tekst. En mørkere lokal skygge bag overskriften kan afhjælpe det og kræver designgodkendelse. [WCAG om minimumskontrast](https://www.w3.org/TR/WCAG22/#contrast-minimum)
- Drev viste ingen valgbare undertekster for de tre videoer. Alle tre afspillede lyd. Indholdet af lydsporene er ikke gennemgået i fuld længde. Undertekster bør gengive tale og betydningsbærende lyd, og betydningsbærende visuel information skal også vurderes for synstolkning. [WCAG om tidsbaserede medier](https://www.w3.org/TR/WCAG22/#time-based-media)
