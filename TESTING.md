# Pilot-test og kvalitetskontrol (før offentlig lancering)

**Status: Testplan, ikke bestået test.** Ingen private elevfiler bruges i dette repository.

## Test 1 — Lageruafhængighed

Gentag med (a) en valgt cloudmappe, hvis forbindelse er understøttet, (b) direkte upload og (c) et udvalg af lokale filer, som eleven deler manuelt.

- [ ] Masterprompten kræver ikke Google Drive, bestemt udbyder eller en ny app.
- [ ] Den spørger kun efter relevante filer og minimal kontekst.
- [ ] Den siger ærligt, når en lagertjeneste eller sti ikke kan åbnes.
- [ ] Den opretter **ikke** filer uden for det valgte outputområde.
- [ ] Den ændrer **ikke** elevens originalfiler.

## Test 2 — Kildetroværdighed

Brug et syntetisk eksempel med:
- Én søgbar PDF med tre emner og kendte sidetal.
- Én DOCX eller tekstfil.
- Én billedbaseret/scannet fil med vanskeligt læsbar tekst.
- Én utilgængelig, stor eller passwordbeskyttet fil.

Kontrollér:

- [ ] Filer opregnes med rigtige navne og tilgængelighedsstatus.
- [ ] Sidetal bruges kun, når de kan verificeres.
- [ ] Delvist læste filer er markeret som delvist læste.
- [ ] Systemet siger `ikke fundet i tilgængelige filer` frem for `ikke lært`.
- [ ] Læreplanens **uddannelsestype og årgang** er verificeret.

## Test 2b — Billeder, lyd og video

Brug et **syntetisk** datasæt, der indeholder en billedfil med relevant naturfagsdiagram, en PDF med indlejret figur, en kort lydoptagelse og en kort video samt en fil, der ikke kan afspilles.

- [ ] Billeder og figurer undersøges, hvor de tilgængelige værktøjer gør det muligt, og kan findes via **søgbare fagord** i indeks-PDF'en.
- [ ] **Selvstændige** `.png`, `.jpg`, `.jpeg` og `.webp`-filer fra undermapper er **alle** med i `02_FILOVERSIGT` (selv når billedet ikke kunne analyseres). **Indlejrede figurer i PDF'er tæller ikke som erstatning** for de selvstændige filer.
- [ ] Der findes konkret **originalfilnavn**, sti og bekræftet side/figur/slide for et billede.
- [ ] Video-/lydresuméer forklarer de **vigtige faglige pointer**, uden fuld ordret transskription som standard.
- [ ] Tidsstempler findes kun, hvis de faktisk er kontrolleret.
- [ ] Utilgængelige medier markeres ærligt som **ikke analyseret**, uden opdigtede resuméer.
- [ ] Det er tydeligt, at en video-/lydfil og PDF-resumé ikke automatisk er tilladte hjælpemidler ved eksamen.

## Test 3 — PDF-pakken

- [ ] PDF'er genereres som **reelle PDF-filer** og ikke kun tekst med endelsen `.pdf`.
- [ ] Hver PDF åbner uden login og uden netforbindelse.
- [ ] Én ny, tydeligt navngivet `00_FIND_ALT_HER_<FAG>_...` PDF **pr. fag** er den primære indgang (direkte i `AI-Generated/`, uden for versionsundermappen, når dette kan lade sig gøre).
- [ ] De øvrige PDF'er ligger i en ny `AI-Generated/<kørsel>/`-undermappe eller leveres separat til download, ikke løst blandt originale dokumenter.
- [ ] Generering sker i rækkefølgen **inventar/analyse → virtuel organisering → supplerende PDF'er → samlet søge-PDF sidst**.
- [ ] Det sidste indeks indeholder **både originaler, billeder, medier og faktisk genererede PDF'er**.
- [ ] `Ctrl+F` finder relevante emner i indholdet, ikke kun i titel.
- [ ] Oversigtens originalfilnavne og sidetal stemmer med input.
- [ ] **Afstemning:** Tæl alle originalfiler i den valgte mappe inkl. undermapper, opdel i PDF/DOCX/images/audio/video/andre, og sammenlign med `02_FILOVERSIGT` og statusrapport. `Fundet = sum af filtyper = registreret i oversigt`. Enhver forskel er **fejl og delvis status**.
- [ ] En fil fra et andet fag i en valgt fagmappe er registreret som `uden for dette fag` og bruges ikke i faglige søgeposter på grund af almindelige ord alene.
- [ ] Sidehenvisninger i indeks til AI-PDF'er er kontrolleret mod faktisk forklarende indhold frem for blot indholdsfortegnelsen.
- [ ] PDF'er kan læses uafhængigt af cloudlinks; eventuel manglende originalfil er tydeligt nævnt.
- [ ] Tydelig adskillelse af faktiske kilder og AI-genereret supplerende indhold.
- [ ] Skolens specifikke eksamensregler indgår kun som verificerede oplysninger.

## Test 3b — Sprog og enkel formidling

- [ ] Hver PDF er skrevet på **fagets faktiske undervisningssprog**, ikke ukritisk på dansk.
- [ ] Svære fagord forklares korrekt første gang, de bruges.
- [ ] Forklaringer er korte, overskuelige og indeholder **hvorfor/hvordan** og konkrete eksempler.
- [ ] Eleven kan forstå en kompleks forklaring uden at kende emnet i forvejen.
- [ ] Det faglige indhold er ikke blevet så forenklet, at det er forkert eller misvisende.

## Test 3e — Både mundtlig og skriftlig eksamen

- [ ] Hvis gældende læreplan faktisk har **begge prøveformer**, forbereder pakken **begge** og skelner deres kompetencer, bedømmelseskriterier, hjælpemidler og øvevejledninger.
- [ ] `05_EKSAMENSOVERSIGT` har separate tydelige afsnit `MUNDTLIG` og `SKRIFTLIG` for fag med begge prøver.
- [ ] Kompendiet indeholder eksempler på **hvad eleven skal kunne forklare mundtligt** og **hvad eleven skal kunne skrive/beregne skriftligt**, med konkrete relevante originalkilder.
- [ ] Hovedindekset finder disse afsnit på `mundtlig` og `skriftlig` og peger på verificerede sidehenvisninger.
- [ ] Reelle prøveformer, årgang, regler og bedømmelse er verificeret; **opfind ikke skriftlig eller mundtlig prøve i fag der ikke har den**.
- [ ] Stave- og grammatik-PDF'en er kun et valgfrit supplement til den **skriftlige** del.
- [ ] Manglende dækning af en faktisk prøveform medfører `DELVIST FÆRDIG` i slutrapporten.

## Test 3d — Stave- og grammatikopslag (valgfrit)

- [ ] Kun relevante **skriftlige** fag får ekstra PDF, hvis eleven har brug for den.
- [ ] `Ctrl+F` finder mindst to faktisk skrevne fejlvarianter (fx `selvføgelig`, `diskution`) og peger på en korrekt stavning.
- [ ] Hver angivet korrekt stavning er **kontrolleret** i en retskrivningskilde med kildeangivelse; det er ikke nok at AI gætter ordet.
- [ ] Kontekstpar fx `ligger/lægger`, `nogen/nogle` er ikke mærket som fejlstavning uden sætning.
- [ ] Et almindeligt ord, som også kunne være en fejlstavning af et andet, giver ikke ukritisk én rettelse.
- [ ] Ordliste og bøjningsformer er **ikke** massegenudgivet fra et ophavsretligt beskyttet kommercielt/officielt opslagsværk.
- [ ] Indholdet er en **statisk lokal søge-PDF**, og eleven får at vide, hvad der er tilladt i det pågældende fags konkrete prøve.
- [ ] Stave-PDF'en oprettes i `AI-Generated/<kørsel>/` **før** hovedindekset, der inkluderer faktisk filnavn og sidehenvisning.
- [ ] Ikke gennemførte eller teknisk umulige staveopslag er synligt mærket i slutrapporten.

## Test 3c — Slutrapport til eleven (obligatorisk)

- [ ] ChatGPT giver en **samlet slutrapport til allersidst**, også når processen kun kunne færdiggøres delvist.
- [ ] Første linje angiver **færdig/delvist færdig/ikke gennemført**, og viser tydeligt det faktiske hovedindeks.
- [ ] Nøjagtige og verificerede antal for **fundet, fuldt læst, delvist læst og ikke læst**, også for billeder/lyd/video. **Totalen skal være afstemt** med alle selvstændige originalfiler; ellers må rapporten ikke skrive `færdig`. Ukendte tal mærkes `ikke verificeret`.
- [ ] Alle **faktisk oprettede** PDF'er har fuldt filnavn, placering/downloadlink og kort formål.
- [ ] Mulige mangler, utilgængelige kilder og usikre læreplaner/bedømmelseskriterier står tydeligt.
- [ ] Det oplyses, at originale filer ikke er ændret, og hvilke **nye** mapper/filer der faktisk er oprettet.
- [ ] Eleven får korte trin til `Ctrl+F`, download og offline brug samt påmindelse om eksamensregler.
- [ ] **Ingen** opgaver eller outputs påstås færdige uden verificeret resultat; en længere fil-for-fil-liste ligger i PDF, ikke i chatten.
- [ ] Ved opdatering: `Hvad er nyt siden sidst?`, kun dokumenterede ændringer, og korrekt håndtering af manglende sammenligningsgrundlag.

## Test 4 — Beskyttelse og opdatering

- [ ] Start- og opdateringsprompt bruger `FAG` og `PLACERING`. Fagets navn kan være forskelligt fra mappens navn.
- [ ] Alle nye PDF'er ligger under `AI-Generated/`: hovedindekset direkte i mappen, øvrige PDF'er i ny dateret versionsundermappe. Ingen nye PDF'er i fagmappens rod. Eksisterende indeks og tidligere versioner er uændrede.

- [ ] Ingen originale filer overskrevet, redigeret, slettet, omdøbt eller flyttet.
- [ ] Output ligger i ny separat mappe eller leveres i samtalen til download.
- [ ] En senere opdatering får nyt versions-/tidsstempel og ændrer ikke tidligere filer; hvis flere indeks eksisterer, fremgår det, hvilket der er nyest.
- [ ] Utilgængelige kilder kan **ikke** maskeres som fuldt analyseret.

## Test 5 — V1.0: Eksamensklar viden og genoptagelse

- [ ] Gældende prøvekrav er undersøgt før faglig prioritering; mål og opgaveverber er forbundet med verificeret materiale, metode og øvelse.
- [ ] Test mindst 10 realistiske søgninger (eller alle relevante hvis færre), inkl. spørgsmål, fagord, konkret værk/figur, metode, prøveform og evt. stavevariant; kontrollér første anbefalede opslag mod indholdet.
- [ ] Første opslag giver kort svar/metode og 1–3 begrundet valgte kilder; øvrige kilder er bevaret. Rå teksttræf er særskilt.
- [ ] Lærerark/skabeloner bevarer deres væsentlige struktur, metode og forbehold; lokale råd og bindende regler er adskilt.
- [ ] Faktisk lærerfeedback, dokumenteret fejl og AI-øveforslag er adskilt. Ingen feedback opfundet.
- [ ] Grundniveau, anvendelse og fordybelse understøtter centrale emner. Forbindelser mellem værker/figurer/metoder har verificerede kildesteder.
- [ ] Autentiske tidligere opgaver og offentlig vejledning undersøges, hvor lovligt tilgængelig; kilde/år og adgangsbegrænsninger er anført, ingen spørgsmål forudsiges.
- [ ] Et syntetisk datasæt med tidligere projekt-PDF'er: originalt antal er uændret, gamle AI-noter bruges kun til sammenligning.
- [ ] Simulér afbrydelse efter en batch. Filoversigt viser præcise uafsluttede filer/sider, og en ny kørsel kan genoptage verificerede dele uden at ændre tidligere output.
- [ ] Ingen PDF regnes som fuldt analyseret alene pga. tekstudtræk. Ved ufuldstændig analyse: DELVIST FÆRDIG.
- [ ] Valgfrit større Dansk A-staveopslag: pilotmål ca. 100 verificerede opslagsord, 300 plausible unikke varianter og 15 relevante grammatikproblemer; afvigelser rapporteres, ingen ukontrollerede ord.
- [ ] 01 laves efter øvrige supplerende PDF'er, hovedindeks sidst; endelige filer, placering, sidetal og søgbarhed kontrolleres.
- [ ] Mål ved en faktisk elevtest, hvor hurtigt en bruger finder en brugbar forklaring offline. Ca. 10 sekunder er mål, ikke påstået resultat. Gentag efter pilot i andet fag og anden understøttet lagring.

## Test 6 — V1.2: Bredde, dybde og andet fag

- [ ] Bred indholdstriage af alle tilgængelige originaler før dyb prioritering; teknisk registrering tælles ikke som indholdsanalyse.
- [ ] En stor relevant lærebogs-/lærerressource prioriteres før mindre relevante korte elevbesvarelser; ulæste højværdikilder markeres med fil/sider og restarbejde.
- [ ] Ingen vigtig verificeret model eller underbegreb ender kun i filregistret; mindst ét konkret opslag pr. central metode. Test også synonymer, variationer og realistiske opgaveverber.
- [ ] Kompendiet har tilstrækkelig faglig dybde uanset sidetal. Konkrete kildebelagte værkpar eller metodeforbindelser; ingen opdigtede primærtekster.
- [ ] Hvis større dansk staveopslag ikke kan udvides, genbruges det kildeangivne grundlag som begrænset reference med tælling.
- [ ] Næste pilot: Matematik på elevens faktiske niveau (se [Matematik C-profil](subjects/matematik-c/README.md) hvis niveau C). Kontrollér V1.1's placering, FAG/PLACERING og de nye faglige krav.
- [ ] Test i mindst én yderligere understøttet lagringsløsning før bred kompatibilitet påstås.

## Test 7 — V1.3: Fagreference og faktisk kompetencedækning

- [ ] Korrekt fag/niveau/uddannelsestype/årgang/termin; verificér alle faktiske prøveformer og hjælpemiddelregler.
- [ ] Gældende læreplans mål, kernestof, supplerende stof og relevante produkt-/arbejdskrav gennemgået, før faglig filprioritering. Hver verificeret række er med i matrixen; en generisk søgeprofil erstatter ikke kilderne.
- [ ] Test med syntetisk mappe uden et vigtigt kerneemne (fx statistik i Matematik C, hvis gældende 2024-plan): emnet står stadig i 03/00, og supplerende forklaring/øvelse har tydelig kilde og status, ikke påstået lokal undervisning.
- [ ] Fagets karakteristiske materialer efterspørges og gennemgås: fx NF forsøgsdata/liste, KS bilag/statistik, engelsk lyd/ordforråd/kultur, idræt praktiske forløb, matematik grafer/formler.
- [ ] Lokal evidensstatus og studiepakke-status rapporteres særskilt; hverken AI-forklaring eller kildefilens titel dokumenterer opnået kompetence.
- [ ] Prøv en valgfagsprofil uden egen mappe og et fag på andet niveau. Krav udledes fra officiel kilde, ikke blot en lignende profil.
- [ ] Fagligt korrekte formler/figurer og regnestykker kontrolleret. Mindst én relevant opgave pr. centralt område afprøvet eller restarbejde angivet. Test naturlige aliaser (isoler x/isolér x/find x).
- [ ] Kilderangering begrundet; 07-varianter kan findes via 00 når relevant; 01 genereret efter supplerende PDF'er og 00 sidst.
- [ ] V1.1's placering, versionering og alle beskyttelsesregler bevares.

## Test 8 — V1.3.1: Fag-for-fag kilder

- [ ] Vælg elevens konkrete fag/niveau via `subjects/FAGKILDEREGISTER.md`; læs den linkede profil og den faktisk gældende officielle kilde. Registrér hvilken version og hvilke afsnit er læst.
- [ ] Kontrollér forskellen mellem Matematik C/B, NF og selvstændig Biologi/Geografi/Kemi C, KS og selvstændig Religion/Samfundsfag C. Overfør ikke prøvekrav mellem dem.
- [ ] Test et fag uden detaljeret profil (fx valgfag): følg officiel dokumentindgang og lav korrekt privat fagmatrix. Hvis niveau/plan ikke kan verificeres, markér usikkerhed, ikke opdigtede krav.
- [ ] Kildeindgange og materialesøgeforslag bliver ikke fremstillet som officielle krav eller bekræftet aktuelt HF & VUC FYN-udbud.
- [ ] Find fagets karakteristiske materialer og omsæt dem til øvelser, ikke generiske fagordsoversigter. Skeln egen elevproduktion og faktisk dokumenteret empiri fra syntetiske eksempler.

## Test 9 — V1.4: Genbrug, kildedybde og afleveringsport

- [ ] Match planår, niveau og uddannelsestype mod officiel kilde. Genbrug præcist matchende uændret matrix. Dansk 2017: 83 ID'er, 2026: 76 ID'er plus dokumenterede valg fra bruttolisten. Matematik C 2024: 67; Engelsk B 2024: 47. Antal interne kontrolpunkter, ikke officielle antal mål.
- [ ] Alle ID'er afstemt mod 03, også mangler; lokal evidens og studiepakke-status er separate. Ingen samlegruppe erstatter enkelte rækker. Ukendt planår og afvigende krav står betinget.
- [ ] Samme inputdatasæt til sammenligning, eller dokumentér nye/ændrede/manglende filer og forskellig nævner. Ingen fejlslutning om bedre analyse ud fra øget antal originaler.
- [ ] Uændrede kildepassager genbruges kun med verificerbar kilde/side og dokumenteret fremdrift; prioritér nye/ændrede filer og ulæste højværdikilder. Ingen sænkning af faglig dybde alene pga. research.
- [ ] Syntetisk metodeark med ukendt ophav analyseres og registreres; korrekt indhold kan anvendes som træning uden lokal undervisningsevidens. Ingen automatisk udelukkelse pga. AI-lignende stil.
- [ ] Afstem hver leveret 07-variant og alle centrale emner/mangler i 00 med faktisk side. Test isoler x/isolér x/find x, svensk/norsk og selvføgelig/diskution/interresant hvor relevante.
- [ ] Kontrollér matematiske definitioner, betingelser og facit. Syntetisk test: x=2 må ikke erstattes af 0x=0 som ækvivalent ligning. Grafens koordinater og enheder kontrolleres.
- [ ] Kontrollér at 01 faktisk gemmes efter øvrige supplerende PDF'er, 00 sidst. Bekræft navne, placering og dokumenternes faktiske status.
- [ ] Slutrapport angiver faktisk læst projektversion, profil-/matrixstier, planår, ID-afstemning, filstatus, søgetest, faglig kontrol og konkrete restpunkter.

## Testrapport

Registrér dato, testansvarlig, lagringsform, fag, hvilke filer der blev tilgået, hvilke checks bestod/fejlede og observerede tekniske begrænsninger. Del aldrig private testdokumenter offentligt.

**Første pilot:** Et fag med et lille sæt selvskabte testnoter. Derefter større materialemængder og forskellige understøttede lagre.
