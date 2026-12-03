# Fagreference og dækningskontrol — obligatorisk V1.4

**V1.4 genbrug først:** Læs [MATRIX_REGISTER](../subjects/MATRIX_REGISTER.md) og [REFERENCE_REUSE_AND_QA](REFERENCE_REUSE_AND_QA.md). Ved bekræftet præcis match og uændret officiel læreplan kan den kildekontrollerede matrix anvendes som allerede undersøgt reference, med aktuel plan-/regelkontrol og opslag i original ved ændring/tvivl. Undgå gentagen fuld genopbygning. Bevar alle valgte ID'er; suppler lokale/ændrede krav. Hvis match mangler, følg nedenstående fulde researchworkflow.

Formål: undgå at AI alene bestemmer fagets indhold ud fra de ord eller dokumenter, der tilfældigvis ligger i elevens mappe. Byg en **uafhængig faglig referenceramme** før filernes faglige analyse. Ingen yderligere obligatorisk PDF; brug den eksisterende 03, 05, 06 og 00.

## 1. Find den korrekte profil
- Identificér fag, niveau, uddannelsestype, læreplansår, eksamenstermin og evt. faggruppe/valgfag. Brug FAG og PLACERING; fagets navn behøver ikke matche mappen. Hold dig inden for elevens adgang. Bekræft relevante overgangsregler; nyeste dokument er ikke nødvendigvis gældende.
- Læs [FAGKATALOG](../subjects/FAGKATALOG.md), slå det enkelte fag/niveau op i [FAGKILDEREGISTER](../subjects/FAGKILDEREGISTER.md), [FAGFOKUS_OG_MATERIALE](../subjects/FAGFOKUS_OG_MATERIALE.md), konkret fagprofil i [subjects](../subjects/README.md) og [BEDOEMMELSE_OG_FAGLIGE_KRAV](../exam-guidelines/BEDOEMMELSE_OG_FAGLIGE_KRAV.md).
- Åbn den gældende officielle læreplan og læs **alle** faglige mål, kernestof, supplerende stof, arbejds-/produktkrav, prøveformer og bedømmelseskriterier (typisk 2.1, 2.2, 2.3, 3.2, 4.2, 4.3; kontrollér faktiske numre). Læs relevante afsnit i den officielle vejledning, formelsamling, vejledende opgaver og hjælpemiddelregler. Følg officielle henvisninger til EMU, fagkonsulentvejledning, eksamensevalueringer og lovligt tilgængelige tidligere opgaver. Find aktuelle dokumenter via ministeriets fagoversigter. Registrér konkret URL, titel, år/version, afsnit/sider, dato og faktisk gennemgået omfang. Generiske søgehypoteser er ikke officielle krav. Skeln en fundet dokumenttitel fra en gennemlæst officiel kilde. Ved profiler fra andre uddannelser end HF: verificér den konkrete HF-anvendelse. Brug ikke en C-profil som dokumentation for B/A-niveau.
- Hvis fagets detaljer ikke er lagret i repoet, udfyld [SUBJECT_TEMPLATE](SUBJECT_TEMPLATE.md) som en privat arbejdsprofil på baggrund af kilderne. Ingen elevdata eller AI-genererede uverificerede profiler sendes til det offentlige repo. Hvis officiel kilde ikke er tilgængelig, fortsæt med verificerede lokale dele og markér ukendt; opfind ikke krav. Bed kun om den manglende information, når afgørende.

## 2. Byg referencematrix før faglig udvælgelse

Nedbryd hvert mål og hvert kernestofpunkt i identificerbare rækker (giv fx egne stabile ID'er M01, K01, S01, P01; ID'er er projektets, ikke ministeriets). Gengiv i egne korte ord, ikke en masse kopieret læreplanstekst. Krav til omfang af undervisningen er ikke krav til PDF'ens sidetal. Faglige mål er kompetencer, kernestof er indhold; de må ikke slås sammen. Lokalt supplerende stof er kun fastlagt af elevens forløb, ikke af nationale oversigter.

| ID | Type og kilde/afsnit | Konkret kompetence/emne | Materiale at finde | Opgavetype/handling | Prøveform | Lokal evidens/status | Ny forklaring/øvelse | Mangler/næste skridt |
|---|---|---|---|---|---|---|---|---|
| M01 | Officielt mål, pkt. 2.1 | [parafrase] | [fx graf, metodeark, forsøgsrapport] | [fx forklare, beregne, analysere] | [verificeret form] | [sti + faktisk side] | [PDF + side efter produktion] | [rest] |

Skeln mellem officielle krav, officiel vejledning, lokal undervisningsbeskrivelse, lokale lærerark, og projektets faglige søgehypoteser. Kontroller at alle rækker fra gældende læreplan er med, også dem som ikke giver søgetræf. Brug referenceprofilen til at opstille søgetermer, synonymer, relevante figurer/formler, begrebshierarki, og en prioriteret liste over forventede dokumenttyper. Find faktiske beviser; brug ikke antal ordmatch, filnavne eller generiske eksempler alene som dokumentation.

## 3. Sammenhold elevens undervisning med den nationale ramme

Find undervisningsbeskrivelse, læse-/værkliste, prøveoplæg, opgavesæt, forsøgs-/feltliste, praktik-/produktionsforløb eller officielle lokalt offentliggjorte eksamensspørgsmål, når relevante og faktisk tilgængelige inden for PLACERING. Brug [FAGFOKUS_OG_MATERIALE](../subjects/FAGFOKUS_OG_MATERIALE.md) til at lede efter fagspecifikke materialer, inkl. billeder, lyd, kode, grafer, tabeller, praktiske produkter og feedback. Søg også i PDF'ers indlejrede billeder og figurer. Værklister og forsøgsrapporter kan være særlig værdifulde i nogle fag; én bestemt dokumenttype er ikke obligatorisk i alle.

Giv **to uafhængige statusdimensioner** for hver række:
- Lokal evidens: DOKUMENTERET (faktisk relevant kilde/side), DELVIST DOKUMENTERET (konkret del eller begrænset analyse), IKKE FUNDET I GENNEMGÅET MATERIALE, IKKE VURDERET.
- Studiepakken: DÆKKET MED FORKLARING OG TRÆNING, DELVIST DÆKKET, MANGLER, IKKE RELEVANT (med begrundelse).

En formelsamling kan dokumentere formelstof, ikke at eleven har gennemført undervisning eller mestret det. Et emne omtalt i en tekst kan ikke alene dokumentere kompetencen. En AI-forklaring kan dække en del af studiepakken, men må aldrig ændre lokal evidensstatus. Ingen karakterprognoser eller påstande om elevens evne alene ud fra noter.

**Eksempel:** Hvis statistik står i gældende læreplan, men ingen statistikopgaver findes i elevens materiale, skal statistik stadig stå i 03. Hvis muligt, forklar statistik i 06 med fagligt pålidelig ekstern kilde, egne verificerede eksempler og tydelig mærkning SUPPLERENDE FAGSTOF — IKKE FUNDET I ELEVENS NOTER. Angiv hvilke konkrete lærerark, datasæt og øveopgaver der ville hjælpe. Manglende lokalt eksperiment/primærtekst/praktisk produkt må ikke erstattes af et opdigtet originalresultat. Træningscases mærkes syntetiske.

## 4. Brug profilen aktivt i PDF-produktion
- 02: materialetyper og dokumenterede/ulæste kilder, prioriteret restarbejde.
- 03: komplet verificeret mål-/kernestofmatrix med begge statusdimensioner, lokale kilder, supplerende kilder og huller; adskil faggruppekomponenter og alle verificerede prøver.
- 04: træning i de handlinger, der bliver bedømt, med feedback og løsningsforslag.
- 05: prøvespecifikke metoder, vurderingskriterier, dokumenterede opgavetyper, hjælpemidler og lokale krav, adskilt fra forslag.
- 06: forklaringer, trin, eksempler, visuelle modeller, ræsonnementer, øvelser og kilder for centrale krav; uddyb mangler med særskilt mærket, pålideligt supplerende fagstof, hvor muligt. Prioritér læringsværdi og ikke fast sidetal.
- 00: søgbare fagord, naturlige elevspørgsmål, opgaveverber, kilde/side, relevante modeller og metoder. Inkludér også manglende kerneemner med faktisk henvisning til 03 og evt. forklaring i 06; aldrig usynliggør et mål bare fordi elevens mappe er tom.
- Brug særskilte formater hvor relevante: matematikformler/grafer, forsøgsark, kildekort, perspektiveringsoversigter, sprogøvelser, praktiske øveplaner, kodeeksempler. Ikke alle fag har både skriftlig og mundtlig prøve; følg de dokumenterede former.

## 5. Dækningsport før aflevering

Afstem alle ID'er i den valgte matrix mod 03, ikke blot grupper af mål. Rapportér forventede, medtagne og manglende ID'er og separate statusser. Ved betinget årgang: rapportér betingede rækker særskilt. Kontroller at 00 har konkrete søgenøgler til mangler og til alle faktiske supplerende emner.
- Sammenlign referencematricen med den faktisk læste læreplan igen: ingen udeladte mål/kernestofpunkter; uklart niveau/år markeres.
- Test mindst én relevant praktisk opgave pr. centralt emneområde eller angiv, hvorfor det ikke kunne testes. Brug uafhængig faglig kontrol af eksempler. Test flere realistiske søgealiaser; manglende søgetræf repareres.
- Rapportér separate optællinger for verificerede referencerækker, lokalt dokumenterede/delvist dokumenterede/ikke fundne/ikke vurderede, og dækkede/delvise/manglende forklaringer i pakken. Ikke sammenbland faglig dækning med filanalyseprocent.
- Hvis officiel kilde kun er delvist gennemgået, eller relevante kompetencer ikke kan dækkes, markér DELVIST FÆRDIG; forklar hvad eleven kan bruge nu og præcis hvad der mangler. Ingen garanti om komplet pensum, censorfokus eller tilladte hjælpemidler.

## 6. Ved nye noter
Læs den tidligere matrix som en arbejdsplan, ikke som uafhængigt fagbevis. Kontrollér læreplansændringer og elevens nye materiale; opdatér verificerede rækker, sidehenvisninger, faglige huller og øveforslag i en ny versionspakke. Bevar tidligere filer og originaler.
