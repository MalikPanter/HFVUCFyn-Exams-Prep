# Matematik C — pilotfag

**Status:** Kildeindgang, ikke færdigt pensum.

## V1.4 — færdig genbrugsmatrix

[Matematik C 2024](MATRIX_HF_2024.md) — 67 kontrol-ID'er. Afstem hver metode, fx analytisk/grafisk/digital ligningsløsning særskilt. Tjek definitioner og regneoperationers betingelser: ækvivalent ligningstransformation ved multiplikation/division kræver samme ikke-nul tal.

## Kildeverificeret eksempel: Matematik C på toårigt hf, 2024

[Officiel læreplan, Matematik C toårigt hf august 2024](https://uvm.dk/media/0e1jxnvs/240613-matematik-c-toaarig-hf-august-2024.pdf) — **kontrollér elevens gældende planår**.

- Pkt. 4.2 skelner mellem **centralt stillet skriftlig prøve** (todelt, med forskellige hjælpemiddelregler) og **mundtlig prøve**. Gælder for denne 2024-læreplan, ikke automatisk tidligere/andre versioner.
- Pkt. 4.3 fremhæver ved den skriftlige prøve bl.a. **matematiske begreber, symbol- og formelsprog, modellering og digitale værktøjer**.
- Ved den mundtlige prøve fremhæves **begreber, enkle ræsonnementer, symbolsprog og matematisk formidling**.

ChatGPT skal derfor lave korte trin-for-trin-forklaringer med **hvorfor en metode virker**, mellemregninger og eksempler, ikke bare formler og facit. Formelsamling og tekniske værktøjer skal tilpasses præcis læreplan og prøveform.

[Se fælles bedømmelsesmetode](../../exam-guidelines/BEDOEMMELSE_OG_FAGLIGE_KRAV.md).

## V1.2 — praktisk matematikpilot

**Kontrolleret 3. december 2026 mod 2024-læreplanen, pkt. 4.2–4.3, og ministeriets vejledning november 2025, s. 23.** Kun hvis denne læreplan faktisk gælder eleven:

- Skriftlig prøve: tre timer, fordelt på to dele à 90 minutter. Ved første del er eneste tilladte hjælpemiddel den officielt udmeldte, rene formelsamling. Projektets PDF'er er **kun træningsmateriale til delprøve 1, ikke et tilladt hjælpemiddel**. Ved anden del forventes digitale værktøjer; kontrollér konkrete regler før brug af de genererede PDF'er.
- Mundtlig prøve: ca. 24 minutters forberedelse og 24 minutters eksamination. Spørgsmål offentliggøres før prøven; gennemgå elevens faktiske offentliggjorte spørgsmål, hvis de findes i det delte materiale. Opfind ikke skolens spørgsmål. Skeln fremlæggelse, ræsonnement og uddybende samtale.
- Metodekrav: skeln mellem beregning, grafisk aflæsning, regression, algebraisk begrundelse og CAS, når opgaven kræver en bestemt metode.

Kilder: [Læreplan 2024](https://uvm.dk/media/0e1jxnvs/240613-matematik-c-toaarig-hf-august-2024.pdf), [vejledning november 2025 v2](https://uvm.dk/media/du3lwyfe/251124-vejledning-til-laereplan-i-matematik-c-hf-november-2025-v2.pdf), [officiel formelsamling 2024](https://uvm.dk/media/yqgcmqzk/241105-mat-c-hf-formelsamling-1udg-web-nov-2024.pdf), [ministeriets fagoversigt](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/fag-og-laereplaner/hf-laereplaner/). Vejledning er ikke en selvstændig bindende læreplan. Verificér også aktuelt niveau (C/B), uddannelsestype, årgang, termin, undervisningsbeskrivelse og hjælpemiddelregler.

### Kvalitetskrav til PDF'er

Følg [V1.2-arbejdsgangen](../../templates/EXAM_READY_WORKFLOW.md).
- Start med faglige metodeark, officielle formelsamlinger og relevante lærebogspassager. Analysér matematik i billeder/grafer, ikke blot tekstudtræk. Registrér akser, enheder, skala, aflæsninger og usikkerheder. Gengiv kun figurer lovligt; egne illustrative figurer skal mærkes.
- Hvert centralt emne: formlens betydning, symboler, betingelser, valg af metode, mellemregninger, kontrol af svar, enheder og fortolkning. Forklar hvorfor hvert algebraisk trin virker. Vis både manuel metode og tilladt digital metode, hvor relevant; antag ikke at CAS er tilgængeligt i delprøve 1.
- Brug både matematisk notation og almindelige danske søgealiaser: fx a=(y2-y1)/(x2-x1), hældning, stigningstal, hældningskoefficient. Skriv også søgbar tekst ved figurer og formler.
- Medtag mundtlig forklaring/enkle ræsonnementer og skriftlige eksempelopgaver med løsninger. Kontrollér selv regnestykker (fx indsættelse i ligning eller uafhængig beregning), ikke kun at facit er skrevet.
- Lad relevante metoder fylde flere sider i kompendiet. Gem alle nye PDF'er under AI-Generated; hovedindeks direkte i mappen, øvrige i ny dateret undermappe.

### Regressionstest — illustrative opgaver, ikke officielle eksamensopgaver

Brug kun emner som er relevante for elevens faktiske læreplan; tilpas med emner fra noter. Test søgeordene og kontrollér om det første opslag giver en anvendelig metode og korrekt kilde/side.

| Søgning | Eksempel til kontrol |
|---|---|
| hvordan finder jeg hældning | Punkter (2,3) og (5,9): a=(9-3)/(5-2)=2; y=2x-1. |
| isoler x; ligning | 3(x-2)=12: x=6, kontrol 3(6-2)=12. |
| skæringspunkt | y=2x+1 og y=-x+7: (2,5). |
| procentvis ændring | 80 til 100: 25 %, ikke 20 %. |
| eksponentiel vækst | f(x)=100*1,05^x: f(2)=110,25; forklar faktor og vækstrate. |
| aflæs graf | Find en faktisk gennemgået figur; akser, skala, enheder og verificeret aflæsning. |
| areal; rumfang | Kasse 2 m × 3 m × 4 m: rumfang 24 m³; skeln m² og m³. |
| regression | Find relevant datasæt; forklar modeltype, parametre, tilpasning og gyldighed. |
| mundtlig eksamen | Forklar hvorfor en hældningsformel virker og hvad a betyder. |
| skriftlig delprøve 1 | Find træningsmetode og klart forbud mod projekt-PDF ved første del under 2024-planen. |
| skriftlig delprøve 2 | Find krav til metode/dokumentation og verificerede værktøjsregler. |

Rapportér hvilke tests faktisk er kørt, og hvilke der ikke passer til elevens niveau. Dette er en syntetisk testplan, **ikke** resultatet af en gennemført test på elevens materiale.

## V1.3 — faglig referenceramme (2024, pkt. 2.1–2.3)

Kildekontrolleret 03.12.2026 i [læreplanen](https://uvm.dk/media/0e1jxnvs/240613-matematik-c-toaarig-hf-august-2024.pdf), s. 1–2. Kontrollér det faktiske planår. De følgende grupper er korte søgenøgler; opdel alle officielle mål og kernestofpunkter i en dækningsmatrix ved kørsel.

| Fagligt område | Materiale at finde | Træning |
|---|---|---|
| Tal og algebra | Regneregler, ligninger, potens/rod, procent og rente | Manuel, grafisk og digital løsning hvor relevant; begrund mellemregninger |
| Geometri | Trekanter, ensvinklethed, Pythagoras, trigonometriske forhold, dynamisk konstruktion | Mærket figur, beregning, konstruktion, betingelser |
| Funktioner | Lineære og eksponentielle modeller, log10, grafer, tabeller, regressionsdata | Oversæt repræsentationer, beregn parametre, vurder modelrækkevidde |
| Statistik og sandsynlighed | Grupperede/ugrupperede data, diagrammer, deskriptorer, udfaldsrum, kombinatorik | Beregn, visualisér, fortolk og kontrollér |

Kompetencer på tværs: ræsonnement og udvalgte beviser, formelsprog, modellering, digitale metoder og faglig formidling. Find lokalt supplerende stof særskilt. En formelsamling dokumenterer ikke gennemført undervisning.

**Præsentation:** Vis rigtige brøker, eksponenter og indekser i væsentlige formler, suppler med søgbar tekst. Tegn egne korrekte grafer/figurer hvor nødvendigt (akser, enheder, skala, punkter, forklaring). Kontrollér alle beregninger og definitioner; fx nævneren angiver antal lige store dele en helhed er opdelt i, ikke delens størrelse. Test både "isoler x" og "isolér x", "find x", "løs ligning". Skeln præcist mellem afvigelse med fortegn og absolut afvigelse. Vis manuel og digital fremgangsmåde separat under de relevante prøvevilkår.

## Officielle kilder

- [Toårigt hf — læreplaner, vejledninger, formelsamlinger og vejledende opgaver](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/fag-og-laereplaner/hf-laereplaner/)
- [Hf-enkeltfag — læreplaner](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/fag-og-laereplaner/hf-e-laereplaner/)
- [Generelle hjælpemiddelregler](../../exam-guidelines/README.md)

**Bemærk:** Der findes forskellige læreplansår og tilhørende formelsamlinger. Vælg aldrig automatisk den nyeste uden at fastslå elevens gældende læreplan.

## Offentligt indhold, som kan tilføjes

- `assignments/`: selvskrevne opgaver med løsninger, tydeligt mærket som øvelser.
- `tools/`: egne gennemgange af metoder, definitioner og henvisninger til officielle formelsamlinger.
- `exam/`: verificerede regler, eksamensformat og tilladte hjælpemidler i den relevante termin.

Private elevfiler må ikke offentliggøres her.
