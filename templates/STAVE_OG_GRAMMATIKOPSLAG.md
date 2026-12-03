# Ekstra PDF: Stave- og grammatikopslag til skriftlige HF-prøver

**Projektforslag implementeret 2026-12-03.** Denne PDF er en **valgfri supplerende del** af en eksamenspakke, og må kun oprettes til fag, hvor det giver mening (først og fremmest skriftlig Dansk A, Dansk som andetsprog, fremmedsprog afhængigt af fag og niveau). Det er **ikke** en erstatning for hovedindekset eller en officiel, komplet ordbog.

## Formål

En elev kan søge på en **fejlstavning, vedkommende selv kunne komme til at skrive** og finde en verificeret korrekt form med en enkel forklaring — offline, med almindelig **Ctrl+F/Cmd+F**. Fx:
- `selvføgelig` → `selvfølgelig` (manglende r)
- `interresant` → `interessant` (et r, to s)
- `diskution` → `diskussion` (den korrekte stavemåde)
- `ligger` og `lægger` → **begge er rigtige ord**; betydning og sætningskontekst afgør valget
- `nogen` og `nogle` → **begge er rigtige ord**; afhænger af betydning og sammenhæng

**Disse eksempler er illustrative**. Ikke alle stavevarianter er egentlige hyppige fejl. Kontrollér ord og bøjningsformer i en pålidelig dansk retskrivningskilde, før de mærkes som korrekte.

## Format og placering

Generér før `01_START_HER` (som laves sidst blandt supplerende PDF'er) og før hovedindekset:

`07_STAVE_OG_GRAMMATIKOPSLAG_<FAG>_<DATO-VERSION>.pdf`

Placér i elevens nye `<fag>/AI-Generated/<kørsel>/`, **kun hvis det aktuelle fag har en relevant skriftlig del og eleven ønsker/har brug for denne funktion**. Hvis oplagsværket bliver meget stort, del det i alfabetiske bind, men bevar en søgbar samlet guide/henvisning. Tilføj filens faktiske navn og relevante opslag til hovedindekset, der stadig laves sidst.

Hver side skal have:
- **Fejlstaveformer** som almindelig, ægte tekst, så de findes med `Ctrl+F`; nøgleordet **skal stå eksakt som det kan være indtastet**. PDF-søgning er ikke automatisk stavekorrektion.
- **Korrekt opslagsform**, evt. grammatisk funktion og bøjning, med dokumenteret kilde.
- En **ultrakort forklaring** og én korrekt eksempelsætning, hvor kontekst er vigtig.
- Markering af `SIKKER STAVEFEJL` vs. `BEGGE FORMER ER ORD – VÆLG EFTER SAMMENHÆNG`.
- Korte alfabetiske sektioner, høj læsbarhed og søgbar indholdsfortegnelse.

### Forslag til opslag

```text
FEJLSTAVNINGER (søg direkte):
selvføgelig · selvfølgelig [korrekt opslagsform]
KORREKT: selvfølgelig
HVORFOR: Der skal være et r efter fø.
EKSEMPEL: Selvfølgelig skal påstanden begrundes.
KILDE: [konkret verificeret ordbogsreference]
```

**Brug ikke fejlstavninger som "korrekte"**, og marker eventuelle ord som skifter korrekt stavning efter kontekst.

## Genbrug eksisterende, kildeangivet grundlag (V1.2)

Læs [Dansk A — genbrugeligt stavegrundlag](../subjects/dansk-a/STAVEGRUNDLAG.md). Brug de kontrollerede opslagsformer med deres faktiske kilder og dato; de plausible søgevarianter er selvstændigt konstruerede og ikke en påstand om hyppighed. Kontrollér normtvivl i Retskrivningsordbogen; DDO er ikke i sig selv normgivende. Udvid i batches med kontrollerede former og dokumenterede fejl fra elevens materiale. Ingen private fejl i det offentlige repo. Et lille brugbart, verificeret grundlag må ikke udelades alene fordi det fulde pilotmål ikke nås; mærk omfang og restarbejde. Hvis grundlaget ikke kan læses, påstå ikke at have brugt det.

## Sådan udvælges stavevarianter

1. **Start med fagets ordforråd**, de ord eleven faktisk møder i sit materiale, samt konkret dokumenterede fejl i egne afleveringer (fil/side, ingen antagelse om elevens evne). Tilføj almindelige danske stavnings-, bøjnings- og grammatikproblemer. For andre undervisningssprog skal der bruges tilsvarende passende sprog- og ordbogskilder.
2. **Verificér korrekt stavning** med den officielle [Retskrivningsordbog 5.1 (gældende udgave)](https://ro.dsn.dk/) / [Dansk Sprognævn](https://dsn.dk/) eller en anden relevant, rettighedsmæssigt tilladt kilde. Dokumentér kilde og tilgængelighed. Undlad at påstå, at en form er korrekt, hvis den ikke er kontrolleret.
3. Generér kun **afgrænsede, plausible fejltyper** (én manglende/ekstra/ombyttet bogstav, e/æ, å/aa hvor relevant, dobbeltkonsonant, sammensætning/mellemrum, nutids-r, sprogfagets karakteristiske fejl). En fejlvariant kan pege på flere korrekte ord: oplist alle rimelige kandidater, **gæt ikke én entydig rettelse**.
4. Sortér, fjern dubletter, og tag kun validerede opslag med. **V1.0 pilotmål for et stort Dansk A-opslag: mindst ca. 100 kildekontrollerede opslagsformer, 300 plausible entydige eller tydeligt tvetydige fejlvarianter og 15 relevante grammatik-/retskrivningsproblemer**, hvis kilder og kapacitet tillader det. Det er et praktisk omfangsmål, ikke en officiel eksamensregel eller et krav om at opfinde indhold. Udvid i kontrollerede batches. En reference på fem ord er en lille prototype: markér mindre output som begrænset, angiv antal og dokumentér resterende arbejde. Prioritér korrekthed og elevrelevans frem for kunstigt at nå et tal. Afsæt en grænse for omfang, så PDF'en forbliver søgbar og brugbar. Dokumentér antal **verificerede** ord, **genererede** stavevarianter og **tvetydige** opslag. **Sig aldrig `alle mulige stavefejl` eller `alle danske ord`.**
5. Tilføj en **grammatiksektion** med relevante regler forklaret på elevsprog, især kontekstvalg som `ligge/lægge`, `nogen/nogle`, `sin/hans/hendes`, nutids-r og sammensatte ord. En statisk PDF kan ikke læse en hel elevsætning og vælge rigtigt automatisk.
6. Fremhæv at **normalt tilladt stave-/grammatikkontrol** i det tekstbehandlingsprogram, eleven må bruge, sandsynligvis er hurtigere end opslag i en kæmpe PDF. Vær tydelig med forskellen på almindelig korrektur og **forbudte AI-baserede omskrivningsfunktioner**.

## Copyright og kvalitet

- **Kopiér ikke hele kommercielle eller officielle ordbøger**, masseudtræk eller deres beskyttede definitioner. [Dansk Sprognævn beskriver](https://dsn.dk/organisation-og-lovgivning/about-the-danish-language-council/), at deres komplette ordlister til sprogteknologi ikke må integreres i en **selvstændig dansk retskrivningsordbog**. Et link til en offentlig ordbog er ikke i sig selv en ret til at genudgive hele ordbogen offline. Derfor skal denne funktion være et selvstændigt, begrænset og originalt **studiehjælpemiddel** med et kurateret udvalg; evt. større fulddækning kræver juridisk/kontraktlig afklaring. Lær at kontrollere hvert ord og skriv egne, korte forklaringer.
- Udled aldrig et komplet ordforråd af en "AI-gættet" liste uden kontrol; ved meget stor liste må projektet beskrive en realistisk delmængde frem for falsk fuldstændighed.
- Lav ikke en levende staveassistent eller et nyt program som "genvej" til at omgå eksamensregler. Denne del er en **passiv, på forhånd genereret PDF**. Den bruger ikke generativ AI under prøven.

## Eksamensregler — check før hver generering og før eleven bruger PDF'en

Den officielle [hjælpemiddeloversigt (senest opdateret 23. februar 2026)](https://uvm.dk/media/odslzaxr/260407-25_31776-4-hjaelpemiddeloversigt-til-de-gymnasiale-proever-2026-april-2002218_1_1.pdf) angiver:
- `§ 30`: Fysisk og lokalt lagret materiale er som udgangspunkt tilladt, **medmindre** bestemmelser for prøven eller læreplanen siger andet (side 4).
- Gængs **stave- og grammatikkontrol i eget tekstbehandlingsprogram** (fx Word med bølgestreg og manuel rettelse) er tilladt; **omskrivningsforslag, AI-genereret tekst og avancerede redigeringsværktøjer** er ikke (side 10–11).
- Den digitale ordbogs særregler (side 9–10), bl.a. forbud mod oversættelse af hele udtryk og hjælpemidler, hvis primære formål er formbestemmelse, skal ikke forveksles med en **statisk lokal læse-PDF**.
- Digitalt værktøj/program kan kræve konkret angivelse i undervisningsbeskrivelsen, når det ikke er et forudsat hjælpemiddel (side 7).

**Vigtigt:** Konkludér ikke automatisk at en bestemt AI-udarbejdet stavnings-PDF er tilladt ved ethvert hold og hver prøve. Kontroller den konkrete prøves regler, gældende læreplan, skolens instrukser og evt. særlige prøvevilkår. Vurdér altid opdaterede regler for prøveterminen. Formuler aldrig `PDF er garanteret tilladt`.

## Testkrav

- [ ] Rapportér faktiske antal verificerede opslagsord, unikke stavevarianter og grammatikproblemer. Hvis pilotmålet ikke nås, markér begrænset omfang og årsag. Skeln dokumenterede elevfejl fra genererede plausible varianter.

- [ ] `Ctrl+F("selvføgelig")` finder et opslag, der tydeligt siger `selvfølgelig`.
- [ ] `Ctrl+F("diskution")` finder `diskussion`.
- [ ] `Ctrl+F("ligger")` viser at korrektheden afhænger af sætningen; det må ikke rettes ukritisk til `lægger`.
- [ ] Alle påstået korrekte stavemåder er kontrolleret i en passende ordbog eller markeret `ikke verificeret`.
- [ ] Før generering er det undersøgt, om funktionen giver mening for **det konkrete fag**.
- [ ] Hovedindekset laves efter denne PDF og refererer til den faktisk oprettede fil.
- [ ] Ingen eksisterende eller originale filer er ændret, og eleven får en tydelig status i slutrapporten.

Se [PDF_OUTPUT_SPEC](PDF_OUTPUT_SPEC.md), [MASTER_PROMPT](../MASTER_PROMPT.md) og [OFFICIAL_SOURCES](../exam-guidelines/OFFICIAL_SOURCES.md).
