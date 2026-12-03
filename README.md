# 🎓 HFVUC Fyn Exams Prep

**Ét søgbart PDF-opslagsværk til hvert fag – dine egne noter, billeder, lyd, videoer og AI-forklaringer samlet i ét indeks.**

Brug ChatGPT til at samle og forstå dine HF-noter. Du bestemmer selv, hvor dine filer ligger. **Ingen ekstra app. Ingen upload til vores GitHub.**

## 🚀 Kom i gang på 1 minut

1. **Find din notemappe** – fx i Google Drive, OneDrive, Dropbox eller på din computer.
2. **Skriv dit fag og placeringen af dine noter** i startprompten herunder. Fx `Historie` i `Google Drive → HF → 2 year → Historie`.
3. **Kopiér prompten til ChatGPT**, og giv adgang til mappen eller de valgte filer.
4. **Åbn `00_FIND_ALT_HER_<FAG>_....pdf`** i `AI-Generated` i din fagmappe (eller download den fra chatten) og brug `Ctrl+F` til at finde det, du mangler.

💡 **Tip:** Det er nemmest, hvis alle dine noter ligger i **én samlet hovedmappe** (gerne med undermapper for hvert fag). Det er kun en anbefaling – **du behøver ikke flytte, sortere eller omdøbe noget**.

📌 **Har du din lærers undervisningsbeskrivelse eller forløbsoversigt?** Læg den gerne sammen med dine noter, så ChatGPT kan sammenligne det, I har gennemgået, med det du har gemt. Det er ikke et krav.

### 📋 Kopiér denne startprompt

**⚠️ VIGTIGT: Udfyld de to første linjer med dit fag og placeringen af dine noter, før du sender prompten.** Du kan også indsætte et link til mappen. En lokal mappe skal deles med ChatGPT via upload eller en understøttet adgangsmetode; en sti alene giver ikke adgang.

```text
FAG: [Skriv dit fag – fx Dansk A eller Historie B]
PLACERING: [Skriv hvor dine noter til faget ligger – fx Google Drive → HF → 2 year → Historie, eller indsæt mappelink]

Jeg vil lave min personlige HF-eksamenspakke.

Læs og følg instruktionerne i:
https://github.com/MalikPanter/HFVUCFyn-Exams-Prep/blob/main/MASTER_PROMPT.md

Hvis du ikke kan læse masterprompten, så sig det med det samme og bed mig indsætte den. Gæt ikke på indholdet.

Find kun den mappe eller de filer, jeg har angivet ovenfor, inklusive relevante undermapper. Hvis navnet eller placeringen er uklar, så spørg mig, inden du læser andre mapper. Jeg giver dig adgang via den lagringsmetode, jeg selv vælger. Du må ALDRIG redigere, flytte, omdøbe, slette eller overskrive mine originale filer.

**Forbered mig til BÅDE mundtlig og skriftlig eksamen, når faget faktisk har begge prøveformer.** Gennemgå kravene for hver prøveform separat: hvad jeg skal kunne forklare højt, hvad jeg skal kunne skrive/løse, hvordan jeg øver begge dele, og hvilke af mine filer der hjælper til hvert mål. Hvis faget kun har én verificeret prøveform, så forbered kun den; opfind ikke andre. Undersøg de officielle eksamenskrav for hvert fag og niveau særskilt, især faglige mål, prøveform og bedømmelseskriterier, så du ikke bruger regler fra et andet fag eller en anden uddannelsestype. Forklar tydeligt, hvad jeg faktisk bliver bedømt på, og markér alt, du ikke kan verificere. **Arbejd i denne rækkefølge:** (1) Fastlæg officielle prøvekrav, registrér og analysér alle tilgængelige originalfiler i håndterbare batches, også billeder, figurer, lyd og video; udeluk tidligere projektgenererede PDF'er fra fagligt kildegrundlag; (2) organisér indholdet virtuelt efter fag, prøveform, emner, opgaveverber og konkrete metoder UDEN at flytte mine originaler; (3) generér supplerende letforståelige offline-PDF'er i en ny AI-Generated-undermappe; (4) lav til SIDST én stor, søgbar `00_FIND_ALT_HER_<FAG>_....pdf` for hvert fag, der viser præcis hvor emner findes i både originalfiler og nye PDF'er. Placér hovedindekset som en helt ny fil direkte i fagets `AI-Generated/`-mappe (uden for den daterede versionsundermappe), når min lagring understøtter det, ellers giv mig filen separat til download. Du må ikke overskrive gamle indeksfiler. Lav også et selvstændigt studiekompendium, der kan bruges uden internet og uden adgang til originalfilerne. **Til relevante skriftlige fag:** Lav gerne en ekstra, statisk stave- og grammatik-PDF med sandsynlige fejlstavninger, kildekontrollerede korrekte former og forklaringer af kontekstafhængige ordvalg; se `templates/STAVE_OG_GRAMMATIKOPSLAG.md`. Den må ikke fremstilles som en komplet ordbog eller som automatisk tilladt ved alle prøver.

**Billeder:** Identificér relevante illustrationer/diagrammer og beskriv dem med søgbare fagord, eksakt filnavn og side/figur. **Lyd/video:** Hvis du faktisk kan analysere dem, lav korte faglige resuméer og det vigtigste at forstå – ingen fuld ordret transskription som standard. Angiv verificerede tidsstempler, hvis muligt. Hvis du ikke kan åbne et medie, så skriv det og opfind ikke et resumé.

**Faglig reference før analyse (V1.4):** Brug først `subjects/MATRIX_REGISTER.md` og `templates/REFERENCE_REUSE_AND_QA.md`. Ved bekræftet match med en uændret officiel læreplan genbrug alle dens stabile ID-rækker frem for at genopbygge den. Kontrollér kildens aktualitet, overgangsregler og hjælpemidler. Afstem hvert ID i 03 med separate statusser. Hvis ingen matchende matrix findes, byg den fra officiel kilde. Brug mere kapacitet på mit faktiske materiale, især nye/ændrede filer og ulæste højværdikilder. Ukendt dokumentoprindelse er ikke automatisk udelukkelse; kontrollér fagligt indhold og mærk anvendelse. Indekser alle centrale emner, mangler og faktiske stavevarianter i 00 med præcise sider. Kontrollér også definitioner og metodebetingelser. Generér og gem 01 efter alle øvrige supplerende PDF'er; 00 til sidst. Oplys faktisk læst projektversion, matrix-/profilstier og ID-dækning i slutrapporten.

**Faglig reference før analyse (fortsat):** Find først den enkelte fag-/niveauindgang i `subjects/FAGKILDEREGISTER.md`. Læs `subjects/FAGFOKUS_OG_MATERIALE.md`, `templates/SUBJECT_REFERENCE_WORKFLOW.md` og den konkrete fagprofil. Find og læs gældende officielle mål, kernestof, supplerende stof, prøveformer og bedømmelse. Byg en reference-/dækningsmatrix FØR faglig udvælgelse: hvert mål/emne → nødvendige metoder/materialer → lokal dokumentation → relevant prøve → forklaring/øvelse → mangler. Søg efter de dokumenttyper og figurer/data, som faget kræver, ikke kun de fagord du allerede kender. Hold lokal dokumentation og studiepakke-dækning adskilt. Medtag også manglende kernestof i 03 og 00; forklar det i 06 med pålidelige eksterne kilder hvor muligt, tydeligt mærket som supplerende og ikke gennemgået i elevens undervisning. Opfind ikke lokale kilder. Brug fagtilpasset præsentation: fx læsbare formler, mærkede grafer, beregningskontrol, kildekort, forsøgsdata eller sprogøvelser. Test almindelige søgevarianter, og begrund kilderangeringen.

**Prioritér analysen:** Lav først bred indholdstriage, derefter dyb gennemgang af de vigtigste kilder: officielle krav, lærerark/lærebøger/værktøjer, primærtekster/figurer, elevbesvarelser/feedback og resterende materiale. Gå ikke direkte til korte afleveringer på bekostning af centrale faglige kapitler. Markér ulæste højværdikilder og genoptagelsesarbejde. Kompendiet må være længere end det kompakte indeks og skal dække relevante underbegreber, modeller og metoder. Ved dansk stavehjælp: genbrug `subjects/dansk-a/STAVEGRUNDLAG.md`, og lever et begrænset, kildeangivet opslag hvis fuld udvidelse ikke er mulig. Skeln mellem tilladte hjælpemidler ved hver delprøve og forberedelsesmateriale.

**Gør pakken eksamensklar:** Følg `templates/EXAM_READY_WORKFLOW.md`. Indekset skal kunne søges med almindelige spørgsmål som 'hvordan analyserer jeg et digt', ikke kun fagord. Giv kort svar, trinvis metode og 1–3 bedste kilder med præcise sider først; bevar øvrige referencer. Læs faktisk indhold, ikke kun teksttræf. Bevar vigtige lokale lærerark og skabeloner, forbind relaterede tekster/metoder, undersøg tilgængelige officielle tidligere prøver og evalueringer, og brug dokumenteret lærerfeedback til målrettede øvelser. Giv grundniveau, anvendelse og fordybelse. Kontrollér mindst 10 realistiske søgninger og vis eventuelt restarbejde med fil-/sideintervaller.

Skriv PDF'erne på fagets undervisningssprog. Brug korte, klare forklaringer, forklar svære fagord og vis konkrete eksempler. Behold de vigtige faglige detaljer.

**Når alt er færdigt, skal du give mig en tydelig slutrapport her i chatten:** Hvad du gennemgik og organiserede, præcist hvor mange filer du faktisk analyserede, hvilke emner/medier og mulige mangler du fandt, alle PDF'er du oprettede med links/placering, hvad du ikke kunne læse, hvad der blev oprettet (ingen originaler må ændres), og hvad jeg skal downloade eller kontrollere. Skriv det kort, nemt og overskueligt. Hvis noget ikke blev færdigt, så sig det ærligt.

Start med at finde ud af, hvilke filer du faktisk har adgang til, og spørg kun om nødvendige oplysninger som fag og niveau.
```

## ✅ Når ChatGPT er færdig

Du får **en samlet slutrapport direkte i chatten**. Den skal vise:

- **Færdig eller delvist færdig?** Og hvilken `00_FIND_ALT_HER`-PDF du skal åbne først.
- **Hvad blev gennemgået?** Antal læste og ulæste filer (også billeder, lyd og video).
- **Hvad blev lavet?** Alle nye PDF'er med tydelige links eller placeringer.
- **Hvad mangler?** Filer, som ikke kunne læses, og usikre eksamenskrav.
- **Hvad gør du nu?** Download til offline brug, søg med `Ctrl+F`, kontrollér eksamensregler.

Alle detaljer om hver enkelt fil findes i **Filoversigt-PDF'en**. Du slipper for en kæmpe liste i chatten.

## 🔎 Først og fremmest: DIN store søge-PDF

**Én vigtig PDF pr. fag: `00_FIND_ALT_HER_<FAG>_....pdf`**. Den ligger direkte i fagets `AI-Generated/`-mappe, så du nemt kan finde den nyeste version. Den må gerne være lang — du skal bare kunne søge i den.

Den viser **hvilket emne → hvilken fil → hvilken side, figur, slide eller videodel**, hvis det er verificeret. Den indeholder også henvisninger til de ekstra studie-PDF'er, som ChatGPT har lavet.

| Hvor finder jeg PDF'erne? | Placering |
|---|---|
| **Hovedindeks** | Direkte i `AI-Generated/`, fx `Historie/AI-Generated/00_FIND_ALT_HER_HISTORIE_....pdf` |
| **Supplerende PDF'er** | I en ny undermappe, fx `Historie/AI-Generated/<dato-version>/` |

**Hvis ChatGPT ikke kan skrive til dit lager**, får du i stedet filerne til download i chatten og kan selv lægge hovedindekset i fagets `AI-Generated/`-mappe. Alle filer skal virke offline.

**Kvalitetstjek:** Før pakken kaldes færdig, skal ChatGPT tælle **alle** originalfiler, også selvstændige billeder, og sikre at samtlige filnavne findes i filoversigten. Materiale fra et andet fag må ikke forveksles med pensum i dit fag. Hvis noget mangler, skal ChatGPT oplyse det.

## 📚 Hvad får du ellers?

| PDF | Hvad kan du bruge den til? |
|---|---|
| **Start her** | Hurtigt overblik over dine materialer |
| **Filoversigt** | Hvad ligger i dine dokumenter? |
| **Pensumtjek** | Hvilke emner eller kompetencer mangler måske? |
| **Repetitionsnoter** | Korte forklaringer – også fra relevante billeder, lyd- og videoindhold |
| **Eksamensoversigt** | **Både mundtlig og skriftlig** prøve (når de findes): krav, bedømmelse og hvordan du øver dig |
| **Offline-studiekompendium** | De vigtigste emner forklaret uden internet eller originale filer |
| **Stave- og grammatikopslag (valgfri)** | Søg efter typiske fejlstavninger og find korrekt ord; forklar også fx *ligger* versus *lægger* |

## ✍️ Ekstra til skriftlige prøver: stavehjælp

I relevante skriftlige fag kan ChatGPT også lave **en ekstra, offline-søgbar stave- og grammatik-PDF**. Skriv fx `selvføgelig` med `Ctrl+F`, og se den korrekte form **selvfølgelig**, hvis denne fejlvariant er medtaget. Den skal også forklare ord som `ligger/lægger`, hvor **begge stavemåder er rigtige**, men kun én passer i sætningen.

Dette er en **valgfri studiehjælp**, ikke et løfte om *alle danske ord og alle fejlstavninger*. En almindelig PDF kan kun finde de stavevarianter, der står som søgbar tekst. ChatGPT skal kontrollere korrekte stavemåder i en troværdig kilde og kontrollere regler for **netop din eksamen**. Se [kravene til staveopslaget](templates/STAVE_OG_GRAMMATIKOPSLAG.md).

## 🔎 Find noget på 5 sekunder

Åbn **`00_FIND_ALT_HER_<FAG>_....pdf`**, og tryk **Ctrl+F** (på Mac: **Cmd+F**).

Skriv fx **drivhuseffekten**. Så kan du finde både en note, et billede af en illustration, en relevant video og et AI-kompendium under samme emne, **hvis de faktisk er tilgængelige og analyseret**. Du får konkret filnavn og verificeret side/figur/tidspunkt.

## 🧠 Let at læse, men fagligt korrekt

PDF'erne skal være **nemme at forstå**, uden lange tekstvægge:

- Korte sætninger og tydelige overskrifter.
- Svære fagord forklaret med almindelige ord.
- Konkrete eksempler og forklaringer af både **hvad**, **hvordan** og **hvorfor**.
- **Fagets sprog:** fx dansk i historie og engelsk i engelsk, medmindre eleven oplyser andet.
- Ingen opdigtede sidetal, kilder eller eksamenskrav.

## 🔒 Dine filer er dine

**Originalfiler må aldrig ændres.** ChatGPT må kun læse de filer, du giver adgang til, og oprette **nye PDF'er**. Dine noter skal ikke lægges i vores offentlige repository.

ChatGPT kan ikke nødvendigvis åbne alle filer eller lagertjenester. Det skal fortælle dig præcis, hvad det faktisk kunne læse, og hvad der mangler.

## 📵 Husk før eksamen

**Download PDF'erne**, og tjek, at de virker **uden internet**. Hvis du vil åbne et originaldokument, skal dét også ligge offline.

**Offline betyder ikke automatisk tilladt til eksamen.** Hjælpemidler afhænger af fag og prøveform. Følg altid skolens og ministeriets gældende regler. ChatGPT bruges til forberedelse – ikke under prøven, medmindre det udtrykkeligt er tilladt.

## ℹ️ Flere oplysninger

- [Genbrugsmatricer pr. læreplansversion](subjects/MATRIX_REGISTER.md) — Dansk A 2017/2026, Matematik C 2024 og Engelsk B 2024.
- [Genbrug, kildeoprindelse og afleveringskontrol](templates/REFERENCE_REUSE_AND_QA.md).
- [Fag-for-fag kilderegister](subjects/FAGKILDEREGISTER.md) — officielle dokumentindgange for hvert katalogfag, niveauer og status på konkrete fagprofiler.
- [Fagets fokus og materialebehov](subjects/FAGFOKUS_OG_MATERIALE.md) — vælg fag og hvilke kilder, metoder og materialetyper der skal undersøges.
- [Fagreference og dækningskontrol](templates/SUBJECT_REFERENCE_WORKFLOW.md) — obligatorisk sammenligning af officielle krav, elevens materiale og den genererede pakke.

- [V1.0: Eksamensklar arbejdsgang, dyb analyse og hurtige opslag](templates/EXAM_READY_WORKFLOW.md)

- [Fuld masterprompt](MASTER_PROMPT.md)
- [Sådan håndteres billeder, video, lyd og søge-PDF](templates/MULTIMEDIA_AND_INDEX_WORKFLOW.md)
- [Stave- og grammatikopslag for skriftlige fag](templates/STAVE_OG_GRAMMATIKOPSLAG.md)
- [Alle HF-fag og valgfag](subjects/FAGKATALOG.md)
- [Hvordan bedømmes de forskellige fag?](exam-guidelines/BEDOEMMELSE_OG_FAGLIGE_KRAV.md)
- [Hvad er en undervisningsbeskrivelse?](exam-guidelines/UNDERVISNINGSBESKRIVELSE.md)
- [Fag og niveauer](subjects/README.md)
- [Officielle eksamensregler og kilder](exam-guidelines/README.md)
- [Ofte stillede spørgsmål](FAQ.md)
- [Privatliv og ophavsret](PRIVACY_AND_COPYRIGHT.md)

**Status: V1.4 – genbrug af kildebaserede, detaljerede matricer for fire læreplansversioner (tre fag), præcis ID-dækningskontrol, effektiv analyse, bedre kildeklassifikation, søgeindeks og afleveringskontrol. V1.3.1 er afprøvet i Dansk A og Matematik C; V1.4 afventer test. 46 kilderegisterindgange og 16 fag-/niveauprofiler er bevaret. Færdige genbrugsmatricer for øvrige fag/niveauer mangler stadig.** Dette er et uafhængigt elevprojekt og ikke en officiel HF & VUC FYN-tjeneste.

---

## 🔄 Har du fået nye noter? Kopiér denne opdateringsprompt

Du behøver ikke starte forfra eller ændre noget i dine mapper. **Udfyld dit fag og placeringen af dine noter igen**, især hvis du starter en ny ChatGPT-chat.

```text
FAG: [Skriv dit fag – fx Dansk A eller Historie B]
PLACERING: [Skriv hvor dine noter til faget ligger eller indsæt mappelink]

Opdatér min HF-eksamenspakke efter instruktionerne i:
https://github.com/MalikPanter/HFVUCFyn-Exams-Prep/blob/main/MASTER_PROMPT.md

Jeg har fået mere undervisningsmateriale.

Gennemgå kun den angivne mappe og dens undermapper samt de filer, jeg udtrykkeligt deler. Hvis du ikke kan finde mappen, så spørg i stedet for at gætte. Sammenlign med sidste dokumenterede filoversigt, hvis du faktisk har adgang til den. Hvis du ikke kan se den tidligere oversigt, så lav en ny gennemgang og sig det tydeligt.

Følg `templates/REFERENCE_REUSE_AND_QA.md`: genbrug matchende matrix fra `subjects/MATRIX_REGISTER.md`, kontrollér gældende plan og afstem hvert ID. Sammenlign faktisk inventar med tidligere version hvis tilgængelig; adskil nye, ændrede, manglende og uændrede kilder. Prioritér dokumenteret restarbejde og nye/ændrede filer. Kontrollér ukendt proveniens uden automatisk udelukkelse; indekser alle mangler og 07-varianter; gem 01 efter øvrige supplerende PDF'er og 00 sidst. Rapportér faktisk version, anvendte profiler og ID-dækning. Slå også fag/niveau op i `subjects/FAGKILDEREGISTER.md` og læs den konkrete profil. Følg også `templates/SUBJECT_REFERENCE_WORKFLOW.md`: kontrollér gældende læreplan og opdatér alle mål-/kernestofrækker, lokale kilder, supplerende forklaringer og mangler. Fagprofilen og den tidligere matrix er arbejdsgrundlag, ikke bevis for at alt er lært. Følg også `templates/EXAM_READY_WORKFLOW.md`: prioritér bred triage og uafsluttede højværdikilder før mindre relevante filer; dæk underbegreber og metoder i kompendiet; genbrug det kildeangivne stavegrundlag hvor relevant; udeluk tidligere AI-output fra originalkilder, genoptag dokumenterede uafsluttede batches, kontrollér ændrede filer, forbedr opgaveorienterede opslag, kilderangering, dybde, lærerfeedback og lokale skabeloner. Kontrollér realistiske søgninger. **Sørg for, at alle verificerede prøveformer er dækket:** både mundtlig og skriftlig, når begge gælder. Opdatér separate mundtlige og skriftlige øveafsnit, kildehenvisninger og eksamensoversigt; ellers markér manglende dækning. Find nye emner fra dokumenter, billeder, lyd og video (hvis du faktisk kan gennemgå dem). Opdatér også et eventuelt stave- og grammatikopslag for relevante skriftlige fag med nye, kildekontrollerede ord og sandsynlige fejlstavninger, når det giver mening. Organisér først referencerne virtuelt; generér derefter nye supplerende studie-PDF'er; opret til SIDST en ny `00_FIND_ALT_HER_<FAG>_....pdf` pr. fag, så også de nye PDF'er indgår i søgeindekset. Placér det nye hovedindeks direkte i fagets `AI-Generated/`-mappe, uden for versionsundermappen, hvis du kan oprette nye filer dér uden at ændre andre. Ingen fuld video-/lydtransskription som standard; lav kort fagligt resumé. Kontroller de gældende fagspecifikke prøve- og bedømmelseskriterier; gæt aldrig på censorernes fokus. Skriv kort og nemt på fagets undervisningssprog, men behold fagligt korrekte begreber og forklar dem.

Lav kun NYE, søgbare, offline PDF-filer: det primære indeks direkte i `AI-Generated/` som ny fil og de andre i en ny dateret `AI-Generated/<kørsel>/`-undermappe, når lagringen understøtter det; ellers til download her i chatten. Du må ALDRIG redigere, flytte, slette, omdøbe eller overskrive mine originale filer eller mine tidligere PDF'er.

**Afslut altid med en komplet, letlæselig slutrapport i chatten:** Hvad er nyt siden sidst, hvilke filer er fundet/læst/delvist læst/ikke læst, hvad er organiseret og lavet, præcis hvilke nye PDF'er er oprettet og hvor, hvad kunne du ikke gøre, og hvilke filer skal jeg downloade? Oplys tydeligt, hvis du ikke kan sammenligne med den tidligere version. Ingen ændringer i originale eller tidligere genererede filer.
```
