# Kravspecifikation — elevens PDF-pakke

**Dette er et internt designgrundlag. Alle slutprodukter til eleven skal være PDF-filer.** Det **store søgeindeks per fag er det primære produkt**. Læs også [MULTIMEDIA_AND_INDEX_WORKFLOW.md](MULTIMEDIA_AND_INDEX_WORKFLOW.md), som fastlægger rækkefølge, placering og håndtering af billeder, lyd og video.

Læs også [EXAM_READY_WORKFLOW.md](EXAM_READY_WORKFLOW.md), den obligatoriske V1.0-standard for kildeprioritering, dyb analyse, opgaveorienterede opslag og genoptagelse.

Læs også [SUBJECT_REFERENCE_WORKFLOW](SUBJECT_REFERENCE_WORKFLOW.md) (V1.3). Fagets officielle reference- og dækningsmatrix bestemmer, hvad der skal findes og forklares; også manglende kerneemner skal fremgå. Skeln lokal evidens og studiepakke-dækning.

V1.4: [Genbrug og afleveringskontrol](REFERENCE_REUSE_AND_QA.md) er obligatorisk. 03 bevarer alle valgte matrix-ID'er, 00 indekserer samtlige centrale emner/mangler samt alle leverede 07-varianter med faktiske sider, 02 skelner proveniens/relevans og analyseomfang. 01 skal færdiggøres og gemmes efter alle øvrige supplerende PDF'er; 00 gemmes sidst.

## Grundprincipper

- **Ingen obligatorisk app, registrering, download af værktøj, JSON, DOCX, HTML eller indeksdatabase.**
- Alle væsentlige oplysninger skal stå inde i PDF-filerne som tekst, så `Ctrl+F` virker **offline**.
- Ét dokument skal kunne læses selvstændigt uden netforbindelse. Kilde-links er supplerende.
- Materialer fra elevens oprindelige filer citeres ved **præcis original filbetegnelse** og dokumenteret side/afsnit, når det kan udledes.
- En henvisning til en fil betyder ikke, at filen medfølger PDF-pakken. Angiv altid, hvis den originale fil også skal downloades separat for at kunne åbnes offline.
- Organisér **referencer virtuelt**, ikke elevens originale mapper og filer. Opret alle nye PDF'er under fagets `AI-Generated/`-mappe; **rør aldrig originalerne**. Hovedindekset ligger direkte i `AI-Generated/`; supplerende PDF'er ligger i en ny `AI-Generated/<kørsel>/`-undermappe. Ingen nye PDF'er placeres løst i fagmappen.
- Brug tidsstempel og versionsoplysninger i navn/metadata. Overskriv ikke tidligere output.

## Minimumsleverancer

### `00_FIND_ALT_HER_<FAG>_<ÅÅÅÅ-MM-DD-VERSION>.pdf` — FÆLLES SØGEPDF

**Dette er den vigtigste PDF og oprettes TIL SIDST, per fag**, når de andre nye PDF'er allerede er genereret og deres faktiske filnavne/sidetal er kendt. Den må gerne være omfattende, men skal være let at navigere.

- **Placering:** Direkte i fagets `AI-Generated/`-mappe som en helt ny fil med unik dato/version (hvis oprettelse i den valgte lagring er mulig), uden for den daterede undermappe med supplerende PDF'er. Hvis der ikke er fagmapper, brug en ny fagopdelt outputmappe uden at ændre originalerne. Hvis skrivning ikke er mulig, levér index-PDF'en **særskilt i samtalen** til manuel placering.
- **Omfang:** Alle faktisk gennemgåede originale dokumenter, **selvstændige JPG/JPEG/PNG/WEBP-billedfiler**, indlejrede figurer, præsentationer, tilgængelige audio/video + alle nye AI-genererede PDF'er. **Alle fundne originale filer skal med i filoversigten, uanset om indholdet kunne analyseres.** Angiv utilgængelige/ikke-gennemgåede filer som begrænsninger; intet må gemmes bag en falsk påstand om fuldstændighed.
- **Fuld faglig søgning:** Hvert væsentligt verificeret underbegreb, model, formel, figur og metode skal kunne findes med konkret forklaring eller præcis sidehenvisning. Et filnavn alene er ikke et brugbart fagligt opslag. Hold indeks kort, men bevar alle relevante fund og originalstier; anbefalede kilder har kort begrundelse, og ulæste lovende kilder markeres separat.
- **Opgaveorienteret opslag:** Faktiske søgestrenge med almindelige elevspørgsmål, opgaveverber og fagord; kort direkte svar/metode; 1–3 bedste verificerede kilder med begrundet rang og præcis placering, derefter øvrige referencer. Rå teksttræf i separat register. Søgning er eksakt tekst, ikke semantisk.
- **Indhold:** En kort startside med `SÅDAN SØGER DU`, indholdsfortegnelse, **alfabetisk emneindeks**, tematisk emneoversigt, oversigt over kildetyper og henvisninger til AI-PDF'er.
- **Hver reference:** Emne og synonymer, **kort beskrivelse af indholdet**, præcis **oprindelig filnavn**, sti/undermappe, kildeformat og verificeret **side/slide/figur/billede/afsnit/tidsstempel**. For AI-genereret PDF: faktisk filnavn og verificeret side.
- **Billedsøgning:** Når et billede/diagram faktisk er visuelt gennemgået, omsæt det til en kort, søgbar tekstlig beskrivelse; gerne en kort billedbeskrivelse og filnavn, eventuelt lovligt genbrugbart miniaturebillede, hvis teknisk muligt. Et fotografi/figur skal kunne findes ved det faglige emne, **selv om billedfilen ikke indeholder tekst**.
- **Video og audio:** Registrér filnavn, kort resumé og faglige hovedpointer **uden fuld transskription som standard**. Inkludér verificerede tidsstempler, når muligt.
- **Status:** Verificeret, delvist analyseret, ikke læst/ikke afspillet. **Angiv antal pr. format og afstem med originalmappens fulde filoversigt**; udeladte filer medfører `delvist færdig`. Fremmede fagfiler må registreres i inventaret, men ikke fejlagtigt bruges som kilde til det valgte fags søgeindeks. Når AI-PDF'er indekseres, skal sider med faktisk forklarende indhold bruges, ikke kun emneord i indholdsfortegnelsen. **Opfind aldrig sidetal, tidsstempler, figurer, resuméer eller kildeindhold.**
- **Offline:** Alt det ovenstående ligger som rigtig, søgbar tekst i PDF'en. Links er kun ekstra hjælp. Hvis et originaldokument ikke medfølger offline, fortæl det, selvom indeks-PDF'en peger på det.

**Illustrativt eksempel — ingen faktisk fil verificeret:**

| Søgeord | Find det her | Originalfil / AI-fil | Præcis placering |
|---|---|---|---|
| Drivhuseffekt; drivhusgasser | Begrebsforklaring og graf | `Noter.pdf` | s. 4, figur 1 |
| Drivhuseffekt | Foto af håndtegnet forklaring | `IMG_0421.jpg` | hele billedet |
| Drivhuseffekt | Videogennemgang (kun hvis analyseret) | `Klima.mp4` | tidspunkt ikke verificeret |
| Drivhuseffekt | Selvstændig letforklaret repetition | `06_OFFLINE_STUDIEKOMPENDIUM_....pdf` | s. 12, hvis kontrolleret |

### `01_START_HER_ÅÅÅÅ-MM-DD.pdf`

- Fag, niveau, type (toårigt hf/hf-enkeltfag), dato og kildegrundlag.
- Generér 01 sidst blandt de supplerende PDF'er. Hovedindekset kan stå som planlagt, endnu ikke verificeret; slutrapporten viser den faktiske status.
- **Kort produktions-/slutstatus** til offline læsning: faktisk analyserede/delvist analyserede/ikke læste filer, oversigt over faktisk oprettede PDF'er med filnavne og placering, begrænsninger, nye versioner og næste trin. Dette skal stemme med den **obligatoriske slutrapport i ChatGPT**, ikke erstatte den.
- Dækning af tilgængelige originalfiler: fundet/læst/delvist/ikke læst.
- Indholdsfortegnelse for PDF-pakken, læseforslag, begrænsninger.
- **Offline-vejledning**: hvilke filer der skal ligge lokalt, og test af søgning uden internet.
- Disclaimer om at tilladte hjælpemidler varierer efter prøve.

**Denne og de andre supplerende PDF'er ligger i en ny `AI-Generated/<kørsel>/`-undermappe.**

### `02_FILOVERSIGT_ÅÅÅÅ-MM-DD.pdf`

**Obligatorisk:** Medtag alle originalfiler fra den valgte mappe, også billedfiler og filer uden analyserbart indhold. Angiv præcise tal per filtype, afstem totalen med kildeinventaret og markér tværfaglige/off-topic-filer særskilt.

| Oprindeligt filnavn | Placering (hvis kendt) | Format | Læst status | Centrale emner | Fejl/usikkerheder |
|---|---|---|---|---|---|

Medtag kildetype, faktisk gennemgåede sider/intervaller, metode (tekstmatch vs. indholdsanalyse), dubletstatus og genoptagelsesliste. Registrér tidligere projektoutput separat og aldrig som uafhængige originalkilder.

Rapporten skal tydeligt oplyse, om resultatet dækker en **udvalgt mappe** eller hele den ønskede samling. Enhver begrænsning skal fremgå.

### `03_LAEREPLANSDAEKNING_ÅÅÅÅ-MM-DD.pdf`

**V1.4:** Genbrug matchende kildekontrolleret matrix fra `subjects/MATRIX_REGISTER.md`; afstem alle valgte ID'er og bevar status pr. række, ikke kun emnegruppe. Medtag alle verificerede mål, kernestofpunkter og relevante prøve-/produktkrav som rækker med officielle afsnit, lokal evidens og separat studiepakke-status, metode, faktisk kilde/side og mangler. Angiv ikke dokumenteret undervisning alene pga. formelsamling eller AI-supplement.

- Hvis der ligger en faktisk **undervisningsbeskrivelse** i det valgte materiale, så tilføj en sektion med holdets gennemgåede forløb og match med elevens dokumenter. Hvis den ikke kunne findes, sig det uden at forveksle fravær af noter med fravær af undervisning.
- Medtag et selvstændigt **kompetence- og metodeindeks**: faglige mål, konkrete måder at demonstrere dem på og dokumenteret elevmateriale. Et simpelt emneord er ikke nok til at konkludere, at kompetencen er dækket.
- Angiv **præcis** officiel kilde, uddannelsestype, årgang, dato for tjek og evt. uafklaret overgang.
- Registrér hvert relevant krav/emne med kildefiler og status: `dokumenteret`, `delvist dokumenteret`, `ikke fundet i tilgængelige filer` eller `ikke vurderet`.
- `Ikke fundet` betyder aldrig `ikke undervist`.
- Undlad at kalde et **vejledende** emne for et bindende eksamenskrav.

### `04_REPETITIONSNOTER_ÅÅÅÅ-MM-DD.pdf`

- Korte og fagligt præcise forklaringer med selvstændigt skrevne eksempler. Medtag verificeret lærerfeedback med fil/side, tydeligt adskilt fra verificerede fejl og AI-forslag, samt målrettede øvelser med løsninger.
- Medtag fagligt nyttige resuméer fra **faktisk analyserede** video- og lydoptagelser, og forklar indholdet på elevens niveau. Medtag ikke ordret transskription som standard. Brug tydelig kildehenvisning og status, hvis mediet kun er delvist gennemgået.
- Marker `AI-genereret opsummering` og skeln fra verificerede originalkilder.
- Hvis relevant: formler, definitioner, eksempler, almindelige misforståelser og henvisninger.
- Undgå at kopiere større ophavsretligt beskyttede passager.

### `05_EKSAMENSOVERSIGT_ÅÅÅÅ-MM-DD.pdf`

**OBLIGATORISK:** Hvis faget har både mundtlig og skriftlig prøve, medtag to **selvstændige, tydeligt navngivne dele** `MUNDTLIG` og `SKRIFTLIG`. Hver del skal indeholde dens egne verificerede krav, vurderingskriterier, øvevejledning, kildehenvisninger og tilladte hjælpemidler. Forbered begge dele, ikke bare den prøveform som tilfældigvis dominerer elevens noter. Hvis kun én form er dokumenteret, undlad at opfinde en ekstra.

- **For hver konkret prøve**: Skriv hvilken fag-/niveau-/uddannelses- og læreplansårgang der er undersøgt, og om dens gyldighed er verificeret for elevens termin.
- **Hvad bliver du bedømt på?** Forklar punkt 2.1 og 4.3 i den gældende læreplan i elevsprog og henvis til officielt dokument og præcist punkt. Skeln mellem bedømmelseskriterier og generelle tips.
- Forklar **hvad eleven kan gøre i praksis** for at demonstrere kriterierne, men mærk AI-eksempler som vejledende, ikke som autentiske prøveopgaver.
- Særligt ved faggrupper skal interne, eksterne og enkeltfaglige prøver holdes adskilt; ved sprogfag skal mundtlige og skriftlige kriterier holdes adskilt; ved praktiske fag medtages begge præstationsformer.
- Aktuelt verificerede prøveformer, regler, officielle referencer og gyldighed. Medtag relevante autentiske tidligere prøveopgaver/evalueringer og lokale skabeloners konkrete vejledning, hvis tilgængelig; skeln mellem krav, råd og AI-eksempler, og undgå at forudsige kommende opgaver.
- Separat afsnit: `Skal bekræftes med skolen`, hvis noget er uklart.
- **Ingen** generalisering om, at PDF'er altid må anvendes under prøven.

### `06_OFFLINE_STUDIEKOMPENDIUM_ÅÅÅÅ-MM-DD.pdf`

- Giv for relevante centrale emner korte dele med **`Til den mundtlige prøve: det skal du kunne forklare`** og **`Til den skriftlige prøve: det skal du kunne skrive/løse`**, når begge findes. Medtag tydeligt mærkede AI-øvelsesspørgsmål, modeller og metodeeksempler, ikke opdigtede officielle prøveoplæg.
- Sørg for, at hovedindekset kan finde disse øveafsnit med søgeordene `mundtlig` og `skriftlig` og nøjagtige sidehenvisninger.

- **Vægt fagets dokumenterede kompetencer og bedømmelseskriterier**, ikke bare en generisk emneliste; medtag praktiske metoder, tekstanalyse, kilder, regnebegrundelser eller forsøgsdata efter faget.
- Kompendiet må være længere end indekset, når det kræves for at forklare fagets verificerede underbegreber, metoder, modeller og formler. Ingen fast én-side-pr.-emne-grænse. Medtag konkret perspektiveringsoversigt for relevante læste værker eller forbindelser mellem formler, data, figurer og metoder med kildehenvisninger. Bevar nødvendige detaljer fra lærerark. For matematik: forklar hvert symbol, forudsætninger, mellemregninger, metodevalg og kontrol af resultat/enheder; adskil træning uden/med værktøjer.
- For centrale emner: grundniveau, anvendelse og fordybelse, med gennemarbejdet eksempel og begrundede forbindelser mellem verificerede værker, metoder, figurer og data. Bevar relevante lokale instruktioner, men mærk deres kilde og status.
- Ét selvstændigt søgbart hæfte med korte, selvstændigt formulerede forklaringer af de emner, som reelt kunne udledes af elevens dokumenter og verificerede læreplanskrav.
- Skal fungere som **offline repetition uden adgang til originalfilerne**. Medtag nødvendige forklaringer, definitioner, regneeksempler og tydeligt mærkede supplerende noter.
- Skal tydeligt vise dokumenteret/ikke dokumenteret indhold og må ikke foregive at være en komplet gengivelse af enhver originalfil.
- Genudgiv ikke hele beskyttede lærebøger, beskyttede billeder eller længere beskyttede tekster. Hvis eleven lovligt selv ejer rettigheder til egne noter, kan vedkommende særskilt bede om en ny PDF-eksportkopi; originalen må stadig ikke ændres.

### `07_STAVE_OG_GRAMMATIKOPSLAG_<FAG>_<DATO-VERSION>.pdf` (valgfri)

- Lav kun hvis det konkrete fag har en relevant skriftlig prøve og hjælp til stavning/grammatik er nyttigt for eleven. For Dansk, genbrug det kildeangivne [stavegrundlag](../subjects/dansk-a/STAVEGRUNDLAG.md), tilføj kontrollerede elevrelevante ord, og aflever et begrænset opslag med tal/status frem for at springe alt over, hvis større udvidelse ikke kan verificeres.
- PDF'en skal indeholde **de konkrete fejlstavninger som søgbar tekst**, ikke kun korrekt stavede ord. `Ctrl+F` er en eksakt tekstsøgning og finder ellers ikke fejlformen.
- Skriv kildekontrolleret korrekt stavemåde, en kort forklaring og fx korrekt bøjningsform; mærk ord der er **forskellige gyldige ord** og skal vælges efter kontekst (fx `ligger/lægger`) adskilt fra sikre stavefejl.
- Brug et realistisk udvalgt ordforråd og plausible fejlstavninger; **påstå aldrig at dække alle danske ord eller alle tænkelige fejl**. Enorme, ukontrollerede lister er dårligere end et pålideligt, hurtigt opslag.
- Kopiér ikke hele kommercielle eller officielle ordbøger eller deres beskyttede definitioner. Dokumentér hvilken retskrivningskilde, der faktisk er brugt.
- Læg PDF'en i `AI-Generated/<kørsel>/`, og inkludér **faktiske opslag** i hovedindekset, som stadig produceres sidst.
- Se den fulde [stave- og grammatik-specifikation](STAVE_OG_GRAMMATIKOPSLAG.md).

## Sprog og læsbarhed (obligatorisk)

**PDF'erne skal kunne forstås af en almindelig HF-elev uden at kende emnet i forvejen.** Gør dem lette at skimme, men komplette nok til en faglig forklaring.

- **Brug fagets undervisningssprog**: fx dansk for historie/matematik og engelsk for Engelsk B, medmindre eleven oplyser noget andet. Oversæt ikke fagudtryk forkert for at gøre dem lettere.
- Skriv korte sætninger og afsnit. Ét centralt budskab ad gangen.
- Definér vigtige fagord første gang, de bruges. Tilføj en kort ordliste ved behov.
- Brug et **konkret eksempel** til hvert kompliceret emne, når det kan gøres fagligt korrekt.
- Forklar mellemled, så eleven kan forstå **hvordan** og **hvorfor** – ikke bare huske en definition.
- Foretræk meningsfulde overskrifter, små underafsnit, punktopstillinger og tydelige sider frem for store tekstblokke.
- Eksempel på emneside: `Kort forklaret` → `Fagord` → `Sådan hænger det sammen` → `Eksempel` → `Kilde i mine noter`.
- For matematik: vis mellemregninger og forklar regneregler. For naturfag: forklar årsager, processer og konsekvenser. For sprogfag: vis korte sætninger på fagets sprog.
- Forenkling må **ikke** udelade nødvendige faglige præciseringer eller fremstille gæt som fakta.
- Gør det tydeligt, hvad der er fra kilder, og hvad AI selv har formuleret.

## Formatering

- Fagtilpasset: matematisk notation med korrekte brøker/indekser/eksponenter og søgbar tekst; egne kontrollerede, mærkede grafer og figurer med akser, enheder og skala hvor relevant. Andre fag: fx kildekort, forsøgsark, perspektiveringsoversigt, sprogøvelser, praktiske forløb. Kontrollér alle regneeksempler og definitionsbetingelser. Ingen opdigtede primærdata.
- Test naturlige søgealiaser (fx isoler x, isolér x, find x). Begrund bedste kilder. Ved faktisk 07: indekser relevante stavevarianter med korrekt fil/side, ikke kun filnavnet.

- A4, fornuftige margener, tydelige overskrifter, læselig størrelse og sidetal.
- Kopiérbar/søgbar tekst (ikke bare rasterbilleder). Hvis et billede eller en scannet figur faktisk kan analyseres visuelt, så skriv **søgbare billedbeskrivelser**. Anvend evt. OCR til tekst i et billede med kvalitetskontrol. **Fuld lyd-/videotransskription er ikke standard**; skriv korte faglige resuméer og relevante hovedpointer, når mediet kan gennemgås.
- Dansk og korrekte danske tegn. For fag med anden undervisningssprog: bevar relevante fagtermer.
- Tydelige henvisninger og statusmarkeringer; farve alene må ikke bære betydningen. Undgå meget tætte sider med kun små filnavne: brug læsbar skrift og tydelige emneoverskrifter, selv ved store indeks.
- Klikbare PDF-bogmærker eller indholdsfortegnelse, hvis værktøjet understøtter det.
- Tjek PDF'erne ved at åbne dem og afprøve mindst 10 realistiske søgninger (eller alle relevante hvis færre) på tværs af opgaveverber, fagord, kilde, medier og prøveformer. Kontrollér første anbefalede kilde mod konkret indhold, og om PDF'en faktisk kan læses lokalt uden net. Rapportér ikke en målt menneskelig opslagstid uden brugertest.

## Versionering uden at ændre originaler

Forslag: `Historie/AI-Generated/2026-11-16-01/`, derefter `2026-11-16-02/`, til **supplerende** PDF'er, mens `Historie/AI-Generated/00_FIND_ALT_HER_HISTORIE_2026-11-16-01.pdf` ligger synligt i AI-Generated-mappen. Datoen er et eksempel. Brug nye mapper og unikke filnavne ved hver kørsel; aldrig overskrivning eller automatisk arkivering/flytning af ældre filer. Hvis der ligger flere tidligere indeksfiler, skal eleven kunne identificere den nyeste version.

Hvis ChatGPT ikke har adgang til at gemme i brugerens foretrukne lagring, leveres PDF'erne som **downloadbare filer i samtalen**, uden at kræve en ny udbyder.
