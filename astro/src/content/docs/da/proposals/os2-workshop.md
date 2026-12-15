---
title: OS2 og Mind over Machine – workshopoplæg
description: Oplæg til en prioriteret samarbejdsbacklog
sidebar:
  hidden: true
---

## OS2 og Mind over Machine

### Fra governance til verificerbar open source-stewardship

#### Formål med workshoppen

OS2 har gennem mange år opbygget en velfungerende model for fælles offentligt ejerskab, finansiering, organisering og leverandørsamarbejde omkring digitale produkter. Mind over Machine har en anden, men komplementær erfaring: at skabe reproducerbare tekniske praksisser, hvor kvalitet, sikkerhed, sporbarhed og vedligeholdelse kan observeres direkte i kodebasen og i udviklingsplatformen.

Formålet er at udforske, hvilke konkrete opgaver OS2 og Mind over Machine kan arbejde sammen om, og at afslutte med en prioriteret liste over muligheder, som kan omsættes til små piloter, tydelige leverancer og realistiske beslutninger.

Vi arbejder ud fra antagelsen om, at OS2 kan bevare sin styrke inden for offentlig produktforvaltning, samtidigt med at der etableres et stærkere og mere verificerbart lag omkring selve open source-leverancen.

#### Hvorfor er emnet aktuelt?

Der er tre samtidige grunde til workshoppen:

1. **2016-rapporten danner fortsat fundament.** OS2's organisering og produktniveauer bygger stadig på rapporten _OS2-organisering_ fra 2016. Den giver en detaljeret model for portefølje, roller, godkendelser, drift og økonomi, men behandler open source som licens- og delingsgrundlag snarere end som en fuldt udbygget teknisk og social arbejdsform.
2. **Den tekniske kvalitet kan ikke læses entydigt fra styringsmodellen.** De nuværende audit-skabeloner spørger ind til mange organisatoriske forhold, men kun i begrænset grad til tests, automatisering, releases, sikkerhed, vedligeholdelseskapacitet og contributor-/maintainer-praksis. Et produkt kan derfor være godt dokumenteret organisatorisk uden at dens tekniske sundhed kan verificeres.
3. **Selvevalueringsprocessen er svær at operationalisere.** Sekretariatet oplever, at der mangler svar, og at produkter ikke konsekvent leverer til den forventede evaluering. Det gør det nødvendigt at skelne mellem det akutte behov for at få styr på data og det langsigtede behov for en proces, som faktisk skaber værdi for både produkter og sekretariat.

Samtidig har OS2 konkrete regler, aftaler, brugermiljøer og leverandørrelationer, som et nyt stewardship-oplæg skal respektere. Oplægget er derfor ikke en påstand om, at OS2-produkterne er teknisk svage. Det er en observation om, at den fælles governance ikke i dag gør den tekniske kvalitet tilstrækkelig synlig, sammenlignelig eller egnet til automatisk verifikation.

## Foreslået fælles ramme

En mulig ramme for samtalen er:

> Bevar OS2's kompetence inden for kollektiv offentlig forvaltning af open source, mens Mind over Machine hjælper med at gøre open source-arbejdet verificerbart, reproducerbart, tilpasset moderne AI-baseret udvikling, kompatibelt med ny lovgivning og generelt mindre afhængigt af manuelt rapporteringsarbejde.

Det er et forslag til retning — ikke en forudbestemt konklusion. Workshoppen skal afgøre, om rammen er relevant, og hvilke dele af den OS2 vil prioritere.

## Budgetramme og forventningsafstemning

Før lean coffee-delen afklares den fælles økonomiske ramme og tidsperspektivet.

- Der er indikeret en samlet ramme på _"op til 100.000 kr."_
- Rammen skal anvendes frem mod rapporteringsfristen ultimo februar.
- Workshoppen skal prioritere en backlog og tydeliggøre, hvad vi får leveret indenfor rammen.

Arbejdet ses som en klassisk Kanban-tilgang: Opgaver hentes prioriteret fra toppen, leveres i afgrænsede bidder og accepteres løbende. Det budgetterede beløb betragtes som en _runway_ — altså den tid og kapacitet, vi har til at lære og levere. Når denne runway slipper op, stopper arbejdet, eller OS2 kan vælge at reprioritere eller udvide rammen. Opgavens præcise afgrænsning, leverance og afrapportering afklares på workshoppen gennem lean coffee og konkretiseres for de højest prioriterede kort.

## Lean coffee-workshop

Workshoppen faciliteres som en lean coffee. De enkelte diskussioner forventes ikke nødvendigvis at nå samme detaljegrad som eksemplerne nedenfor.

### Før diskussionen

1. **Brainstorm emner:** Alle skriver spørgsmål, problemer og mulige arbejdsopgaver på kort.
2. **Præsenter kort:** Hvert kort forklares kort af stilleren uden forudgående diskussion.
3. **Gruppér:** Relaterede kort samles i grupper.
4. **Prioriter:** Deltagerne fordeler deres _dot votes_ på de grupper, de vil undersøge først.

### Under diskussionen

1. **Timebox:** Hvert valgt emne behandles i fem-minutters intervaller. Hver timebox afsluttes med en _roman vote_ (👍👎), hvor simpelt flertal afgør, om emnet afsluttes eller forlænges med endnu en timebox.
2. **Afklar:** I samtalen forsøger vi at identificere det underliggende _problem_, en mulig _løsning_ og den forventede _værdi_. Vi vil ikke nødvendigvis nå at kortlægge alle tre.

### Ved afslutningen

1. **Prioriter:** Forslag til opgaver placeres efter en første MoSCoW-vurdering.
2. **Konkretiser næste skridt:** For hver af de 2–5 højest prioriterede muligheder udarbejdes et minimalistisk arbejdskort.

Antallet er variabelt med vilje: Der skal være nok prioriterede _must haves_ til at sikre en meningsfuld brug af runway'en, men også _should haves_, som kan tages ind, hvis der er kapacitet. Det gør prioriteret værdi — ikke en låst “iron triangle” af omfang, tid og pris — til arbejdsrammen:

| Felt          | Indhold                                                          |
| ------------- | ---------------------------------------------------------------- |
| Problem       | Hvilket konkret problem skal forstås eller afhjælpes?            |
| Mulig løsning | Hvilket eksperiment, review eller arbejdsprodukt kunne afprøves? |
| Værdi         | Hvem får glæde af det, og hvilken friktion reduceres?            |
| Næste skridt  | Hvad skal være afklaret før en pilot kan begynde?                |
| Ejer          | Hvem tager næste kontakt eller undersøgelse?                     |
| Accept        | Hvem vurderer og accepterer leverancen for OS2?                  |

Omfang, forudsætninger og endelig Kanban-placering kan fastlægges efter workshoppen. Rækkefølgen kan ændres, hvis læring fra de første leverancer giver grund til at reprioritere.

### Succeskriterier

Workshoppen er lykkedes, hvis deltagerne forlader den med:

- en prioriteret backlog med fælles ejerskab;
- 2–5 muligheder, der er tydelige nok til videre afklaring;
- mindst én realistisk opgave, som kan afgrænses og påbegyndes straks uden en stor ny governance-proces;
- tydelige ejere af de næste undersøgelser;
- en fælles forståelse af, hvilke afklaringer kræver menneskelig dialog, og hvilke kan automatiseres;
- en prioriteret rækkefølge for, hvilke bidder der kan leveres inden for budgettet;
- en leverancehypotese med afgrænset omfang, deadline og tydelig OS2-modtager;
- en aftale om afrapportering og løbende kontakt, så forventninger ikke først afklares efter projektstart.

## Eksempler

Afsnittene nedenfor er **inspirationskort**, ikke færdige anbefalinger og ikke en skjult dagsorden. De viser eksempler på, hvordan en samtale kan rammesættes omkring _problem_, _mulig løsning_ og _værdi_. De kan tilsidesættes, omformuleres, deles op eller erstattes fuldstændigt af deltagernes egne kort.

Detaljeringsgraden er kun medtaget for at gøre mulighederne konkrete. Lean coffee-diskussionen forventes at stoppe ved et forstået problem, en mulig løsning og en vurdering af den værdi retningen ville skabe.

### A. Indsamling af selvevalueringer frem mod årsrapport

**Problem:** Sekretariatet mangler et aktuelt og ensartet materialegrundlag, inden den kommende årsrapport skal være færdig. Samtidig kan produkter og projekter ikke realistisk forventes at udfylde omfattende manuelle beskrivelser med kort varsel.

**Mulige afprøvninger:**

- Foretage en hurtig desk review af en begrænset produktportefølje.
- Indsamle eksisterende repository-, dokumentations- og kontraktdata i stedet for at bede om gentagelser.
- Klassificere mangler som “dokumenteret”, “observeret”, “ukendt” eller “kræver opfølgning”.
- Levere en tydelig statusrapport til sekretariatet, inklusive hvilke produkter der kan vurderes nu, og hvilke der kræver dialog.
- Dokumentere, hvor meget manuelt arbejde den nuværende proces kræver.

**Værdi:** Det vil give et indblik i, hvor arbejdskrævende den halvårlige selvevaluering er i praksis, samtidig med at vi konkret kan belyse, hvor meget data der er redundante og kan udledes af eksisterende kilder. Det giver også et konkret billede af, hvad der fortsat kræver manuelt arbejde. Opgaven kan dermed danne grundlag for den aktuelle rapport — om end med synlige huller — og samtidig pege på, hvordan selvevalueringen og rapporten om governance kan optimeres.

### B. Modernisering af 2016-governance

**Problem:** Rapporten er god til at beskrive ansvarsorganer, produktniveauer, porteføljestyring og offentligt ejerskab, men den mangler et aktuelt open source-lag — både hvad angår teknisk kvalitetssikring, design- og metodeidealer og opbygning af praksisfællesskab.

**Mulige afprøvninger:**

- Review af 2016-rapportens antagelser mod OS2's nuværende praksis.
- Adskillelse af organisatorisk produktstatus fra teknisk softwaremodenhed.
- Beskrivelse af roller for owner, steward, maintainer og contributor.
- Tydelig adskillelse mellem kodeprojekt, release, installation, drift, support og SLA.
- Afklaring af private aktørers mulige vej ind i bidrags- og maintainer-roller.
- Afgrænsning af kodeprojekt, produktforvaltning, drift og økonomi som forskellige ansvarsdomæner.

Dette kan give et moderniseringsforslag, hvor hovedparten af den etablerede forvaltningsmodel bevares og i højere grad suppleres — snarere end erstattes.

**Værdi:** OS2 får et samlet bud på, hvilke dele af styringsmodellen der bør bevares, og hvor et særskilt lag for open source og stewardship vil tilføre den største værdi.

### C. OSS Stewardship og teknisk baseline

**Problem:** OS2 mangler en fælles, verificerbar "How We Work" standard for, hvordan open source-projekter udvikles, releases, sikres og vedligeholdes.

**Mulige afprøvninger:**

- Udforme en fælles OS2-policy for “How we work”.
- Definere en teknisk basislinje, som kan kontrolleres automatisk i repoet.
- Afprøve en teknisk baseline på et eller få repositories.
- Afklare, hvilke krav der bør være obligatoriske, og hvilke der bør følge “følg eller forklar”.
- Undersøge, hvordan maintainer- og stewardansvar kan aflæses eller forankres i platformen.
- Kvalificere en ansvarlig anvendelse af agenter under samme sporbarheds- og kvalitetskrav som mennesker.
- Udvikle værktøjsunderstøttelse af kontinuerlig og automatisk rapportering.
- Udvikle eller adoptere konkrete eksempler på værktøjsunderstøttelse (DevX) og automatisk rapportering.

**Værdi:** Tekniske forventninger bliver eksplicitte og verificerbare, samtidig med at OS2 kan teste i et begrænset omfang, hvilke standarder der faktisk fungerer. Mulige tekniske emner kan eksempelvis være reproducerbare miljøer, signerede commits, dokumentation, der kan bygges til statisk website, test og code coverage, statisk analyse, sårbarhedsscanning, releasepraksis eller AI-instruktioner.

Mange af disse kvalitetsmarkører vil være standard i modne open source-produkter og noget, man normalt forventer at finde. At de rent faktisk findes og anvendes i OS2-regi, vil gøre kvaliteten synlig og sammenlignelig. Fælles standarder kan også skabe større samhørighed mellem produkterne og gøre det enklere at stille konkrete krav til leverandører og bidrag.

### D. Automatiseret governance-data

**Problem:** Den nuværende proces kræver, at produkter manuelt indberetter oplysninger, som i vidt omfang allerede findes i repository, CI, teamstruktur, releases, NextCloud-dokumenter eller sikkerhedsværktøjer.

**Mulige afprøvninger:**

- Kortlægge hvilke auditkrav, der allerede kan verificeres automatisk.
- Afklare, om et minimalistisk og versioneret manifest samt en scanner kan bruges til en automatiseret dataindsamlingsproces — for eksempel et CLI-værktøj som `os2audit`, der læser og fortolker en `.governance.yaml` i hvert repository.
- Vurdere, hvilke få oplysninger der fortsat må kræve menneskelig erklæring eller dialog.

**Værdi:** Governance-status kan rapporteres løbende som en del af de etablerede pipelines, uden krav om manuel fritekstindberetning. Produkterne skal fortsat holde deres kilder og dokumentation opdateret, men skal ikke indrapportere det samme materiale igen som en manuel process hvert halve år.

### E. Et risikobaseret hazard- og mitigation-rammeværk

**Problem:** Ikke alle ændringer eller mangler har samme betydning. Et fuldt katalog med identiske krav til alle produkter og projekter skaber unødig bureaukrati, mens reelle risici kan forblive skjult i den nuværende rapportering.

**Mulige afprøvninger:**

- Definere relevante hazards, eksempelvis kodeoprindelse, breaking changes, sårbare afhængigheder, manglende reproducerbarhed og afhængighed af en enkelt maintainer.
- For hvert hazard angive kontrol, forventet evidens, mulig mitigation og risikoejer.
- Lade automatiske checks håndtere den kontinuerlige verifikation.
- Kræve menneskelig accept kun ved risici, afvigelser eller beslutninger, der ikke kan afgøres maskinelt.

**Værdi:** En risikobaseret terminologi, der er kendt fra regulerede miljøer, kan hjælpe med at undgå identiske krav til alle produkter og samtidigt gøre afvigelser, kompensation og accept mere synlige.

Vision: Med tiden kan OS2 i samarbejde med SKI udvikle udbudsstandarder for offentlige open source-projekter, som gør høj kvalitet synlig. Ikke gennem dyre manuelle procedurer, men gennem fælles standarder og automatisering. Både billigere og bedre: Lean Software Development.
