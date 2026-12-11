
# Projektbeskrivelse

- Projekt: dimaAEP – Professional Portfolio.
- Individuelt eksamensprojekt på multimediedesigneruddannelsen ved Zealand.
- Udvikl en responsiv one-page portfolio for en Video Editor med specialisering i Adobe After Effects.
- Målgruppen er danske content creators, virksomheder, kreative bureauer og potentielle arbejdsgivere.
- Formålet er at præsentere kompetencer, videoprojekter og samarbejdsmuligheder.
- Det færdige Figma-design er den primære reference for layout, indhold og interaktioner.

Figma:
https://www.figma.com/design/dkHKw6ZBfmon2BOEQFRCec

Desktop:
https://www.figma.com/design/dkHKw6ZBfmon2BOEQFRCec?node-id=1-13

Mobile:
https://www.figma.com/design/dkHKw6ZBfmon2BOEQFRCec?node-id=129-181


# Teknologier

- HTML5.
- CSS3.
- Vanilla JavaScript, hvor nødvendigt.
- CSS Grid og Flexbox til responsivt layout.
- Git og GitHub til versionsstyring.
- Figma som designreference.
- Simply.com til statisk webhosting.
- Projektet skal kunne åbnes direkte via index.html eller en lokal udviklingsserver uden build tools.


# Projektstruktur

Anvend følgende struktur som udgangspunkt:

dimaAEP-portfolio/
├── AGENTS.md
├── README.md
├── .gitignore
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
├── images/
├── icons/
└── fonts/

- Følg projektets eksisterende fil- og mappestruktur.
- Opret kun filer og mapper, der faktisk anvendes.
- Anvend relative filstier.
- Hold HTML, CSS og JavaScript adskilt.
- Anvend CSS custom properties til centrale designvariabler.
- Dokumentér projektets struktur og lokale opstart i README.md.


# Arbejdsform

- Læs AGENTS.md og den aktuelle opgavebeskrivelse før arbejdet påbegyndes.
- Undersøg eksisterende kode, assets og Git-status, før der foretages ændringer.
- Anvend den seneste version af Figma-designet.
- Brug Figma MCP og relevante værktøjer, når de er tilgængelige.
- Genbrug eksisterende kode og komponenter, hvor det er muligt.
- Foretag kun de ændringer, der er nødvendige for at løse opgaven.
- Bevar eksisterende funktionalitet ved efterfølgende rettelser.
- Gæt ikke, hvis væsentlige oplysninger, assets eller links mangler.
- Gør brugeren opmærksom på modstridende krav og tekniske begrænsninger.
- Kontrollér ændringerne, før opgaven afsluttes.


# Andre vigtige ting ift. jeres projekt

## Design og indhold

- Følg det godkendte Figma-design for desktop og mobile.
- Desktopreference: 1440 px.
- Mobilreference: 402 px.
- Anvend fleksible layouts frem for faste viewportbredder.
- Anvend Inter som primær skrifttype.
- Bevar eksisterende tekster, billeder, logo, spacing og visuelle hierarki.
- Anvend dansk som hjemmesidens primære sprog.
- Bevar eksisterende engelske fagbegreber.
- Anvend den professionelle titel Video Editor, ikke Motion Designer.

## Farvepalette

- Primær hvid: #F4F4F0
- Sekundær grå: #A6A6A6
- Mørkegrå skillelinje: #3B3B3B
- Sort baggrund: #080808
- Øvrige farver og komponenternes konkrete farvevalg skal følge Figma.

## Informationsarkitektur

Bevar følgende sektioner og rækkefølge:

1. Header / Hero.
2. Udvalgte projekter.
3. Om mig.
4. Samarbejdsproces.
5. Kontakt.
6. Footer.

## Funktionalitet

- CTA-knapperne skal navigere til de relevante sektioner på samme side.
- Videothumbnails skal åbne deres respektive Google Drev-links i en ny fane.
- Alle 15 accordions skal kunne åbnes og lukkes individuelt.
- Flere accordions skal kunne være åbne samtidigt.
- Accordions skal automatisk skubbe efterfølgende indhold ned.
- Bevar eksisterende hover-states og interaktioner fra Figma.
- Kontaktformularen skal udelukkende være en frontend-komponent.
- Kontaktformularen skal understøtte almindelig feltvalidering uden at sende, lagre eller overføre oplysninger, heller ikke hvis JavaScript ikke indlæses.
- Formularen må ikke give indtryk af, at en henvendelse er sendt.

## Git og GitHub

- Bevar eksisterende repository og commit-historik.
- Anvend .gitignore til IDE-filer, systemfiler og midlertidige filer.
- Tilføj ikke store videofiler til repository.
- Foretag ikke commits, push eller deployment uden brugerens godkendelse.


# Begrænsninger

- Redesign ikke hjemmesiden uden godkendelse.
- Ændr ikke eksisterende indhold uden godkendelse.
- Tilføj ikke nye frameworks, biblioteker eller dependencies uden tilladelse.
- Implementér ikke PHP, backend, database eller eksterne formularservices.
- Implementér ikke reel formular- eller e-mailafsendelse.
- Vis ikke pop-ups, modals eller falske afsendelsesbekræftelser ved formularen.
- Tilføj ikke funktioner eller sektioner, som ikke er efterspurgt.
- Opfind ikke videolinks, kontaktoplysninger, projekter, kompetencer eller testresultater.
- Anvend ikke tilfældige billeder fra internettet som erstatning for manglende assets.
- Implementér ikke Figma-designet som ét samlet billede.
- Undgå unødvendig absolut positionering, inline styles og inline JavaScript.
- Undgå dublerede CSS-regler og ubrugt kode.
- Foretag ikke destruktive Git-handlinger.
- Implementér ikke tracking eller analytics uden godkendelse.


# Test og kvalitet

## Visuel kontrol

- Sammenlign hjemmesiden med Figma på desktop og mobile.
- Kontrollér typografi, farver, billeder, spacing og komponenter.
- Anvend browser- og screenshot-værktøjer, hvis de er tilgængelige.

## Funktionalitet

- Test begge CTA-knapper.
- Test alle tre Google Drev-links.
- Test alle 15 accordions og deres dynamiske layout.
- Test kontaktformularens frontend-validering.
- Kontrollér, at formularoplysninger ikke sendes eller lagres.
- Kontrollér filstier, assets og browserkonsollen.

## Responsivitet

- Test mobil, tablet og desktop.
- Kontrollér relevante skærmbredder mellem 320 og 1920 px.
- Kontrollér, at der ikke forekommer overlap, afskåret indhold eller vandret scrolling.

## Tilgængelighed

- Arbejd med WCAG 2.2 AA som målsætning.
- Anvend semantisk HTML og korrekt overskriftshierarki.
- Anvend lang="da" og én logisk H1.
- Anvend et tilgængeligt skip-link.
- Kontrollér tastaturnavigation, focus-states og farvekontrast.
- Anvend relevante alt-tekster og formularlabels.
- Respektér prefers-reduced-motion.

## SEO og performance

- Implementér title, meta description, charset og viewport.
- Optimér billeder og fontfiler.
- Anvend lazy loading på relevante billeder under første viewport.
- Undgå unødvendige eksterne requests.
- Gennemfør Lighthouse-tests, hvis værktøjerne er tilgængelige.
- Dokumentér fejl, begrænsninger og tests, der ikke kunne gennemføres.
- Påstå ikke, at en test er gennemført, hvis den ikke er udført.


# Svar fra CODEX

Svar på dansk og anvend korte, konkrete opsummeringer.

Efter hver afsluttet opgave skal du beskrive:

- Hvad der er implementeret eller ændret.
- Hvilke filer der er oprettet eller ændret.
- Væsentlige tekniske valg.
- Hvilke tests der er gennemført.
- Relevante fejl, risici eller begrænsninger.
- Eventuelle manglende oplysninger eller assets.
- Hvad brugeren eventuelt selv skal gøre.
- Forslag til commit-besked, hvor relevant.

Skeln tydeligt mellem implementeret, testet og ikke testet funktionalitet.
