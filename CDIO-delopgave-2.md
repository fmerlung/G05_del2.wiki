## Indledning

IOOuterActive har fået endnu en opgave, og rollerne er de samme som sidst. I denne opgave skal I bl.a. vise, at I kan bruge klasser, relationer og GRASP.

## Kundens vision:

Vi blev imponeret over jeres terningespil og vil derfor gerne have at I udvikler et nyt spil til os. Ligesom tidligere skal det være et spil mellem 2 personer, der kan spilles på maskinerne i DTU’s databarer, uden bemærkelsesværdige forsinkelser.
Spillerne slår på skift med 2 terninger og lander på et felt med numrene fra 2 - 12. At lande på hvert af disse felter har en positiv eller negativ effekt på spillernes pengebeholdning. (Se den følgende feltoversigt), derudover udskrives en tekst omhandlende det aktuelle felt. Når en spiller lander på Goldmine kan der f.eks. udskrives: “Du har fundet guld i bjergene og sælger det for 650, du er rig!”.
Spillerne starter med en pengebeholdning på 1000. Spillet er slut når en spiller når 3000. Spillet skal let kunne oversættes til andre sprog. Det skal være let at skifte til andre terninger.
Vi vil gerne have at I holder jer for øje at vi gerne vil kunne bruge spilleren og hans pengebeholdning i andre spil.

### Feltliste:
| Antal øjne | Feltnavn                  | Balanceændring |
|:----------:|---------------------------|---------------:|
| 2          | Tower                     | +250           |
| 3          | Crater                    | -100           |
| 4          | Palace gates              | +100           |        
| 5          | Cold Desert               | -20            |
| 6          | Walled city               | +180           |
| 7          | Monastery                 | 0              |
| 8          | Black cave                | -70            |
| 9          | Huts in the mountain      | +60            |
| 10         | The Werewall              | (extra turn) -80 |
| 11         | The pit                   | -50            |
| 12         | Goldmine                  | +650           |

I kan ligesom sidst benytte GUI’en hvis I har overskud til det. Husk at tilrette feltnavne i GUI'en vha. dennes metoder.

## Versionering
Kunden ønsker efterfølgende at kunne arbejde videre på systemet og ønsker at kunne følge med i, hvordan udviklingen er foregået, herunder se de enkelte gruppemedlemmers bidrag. 

I afleveringen skal I derfor også levere et GIT repository (mappen .git) hvor kunden kan se hvilke commits, der er foretaget, og af hvem. Plus en zipfil med IntelliJ-projektet. (Hvis man laver en zip-fil af projektmappen, bliver .git-mappen inkluderet helt automatisk) 
Alternativt kan afleveres et link til et repository på nettet eks. https://github.com/cbudtz/TestRepo42.git. 
Der skal committes hver gang en delopgave er løst eller forbedret (dvs mindst én gang i timen når der arbejdes på projektet). 
Med hver commit gives en kort beskrivelse, der forklarer, hvad der er blevet lavet. Det skal tilstræbes at committet kun indeholder relevante ændringer (andre ændringer, såsom formatering eller omstrukturering skal ske i et separat commit).
Ligesom sidst, skal I sørge for kun at tjekke kode ind i masteren som er testet og kører. 

### Projektlederens bemærkninger:
Det er tilladt at lave udskrifter på engelsk, men vær konsekvent. 
Overhold objektorienteret design principper. (NB.  [GRASP](https://en.wikipedia.org/wiki/GRASP_(object-oriented_design)) principperne Creator, Controller, Høj binding (High Cohesion), Information Expert, Lav kobling (Low Coupling) introduceres senere.
Rapporten kunne have samme struktur som CDIO_del1
Benyt de terninger I allerede har lavet.
Vi vil foreslå, at I løser opgaven i følgende rækkefølge:

### Krav og analyse:
Udarbejd følgende artifacts:
Kravliste
Use case diagram
Use case beskrivelser (alle i en brief-udgave og en central i en fully-udgave)
Domænemodel
Systemsekvensdiagram (beskriv kun de mest centrale operationer)

### Design:
Udarbejd følgende artifacts:
Designklassediagram
Sekvensdiagram (vælg kun de mest centrale klasser)
Ikke obligatorisk: Beskrivelse af anvendte GRASP-mønstre

**Kode** 
Lav en klasse Spiller der indeholder en spillers attributter og funktioner.
Lav tilsvarende en klasse Konto der beskriver Spillerens pengebeholdning.
Overvej hvilke typer attributterne i Spiller, samt i Konto skal have. Lav passende
konstruktører.
Lav passende get og set metoder.
Lav passende toString metoder.
Tilføj metoder til at indsætte og hæve penge på en Konto.
Ændr nu Konto-klassen således at der ikke kan komme en negativ balance, ligeledes skal metoderne fortælle om transaktionen er blevet gennemført (Hint: brug statementet return til at returnere denne information).
Lav det spil kunden har bedt om med de klasser I nu har.
Hvis I vælger at bruge GUI’en kan I evt. benytte metoderne i Bilag 1.
Husk at skrive en oversigt over pakkerne og deres klasser - klassernes ansvarsområder og evt. spændende funktioner. 

### Test
Kunden ønsker at programmet er overbevisende afprøvet og ønsker at kunne gentage afprøvningen. 
I skal have afprøvningskoden med i projektet (vi foreslår et antal JUnit tests).
Lav en test der sandsynliggør at balancen aldrig kan blive negativ, uanset hvad hæv og indsæt metoderne bliver kaldt med.
Tilføj andre relevante tests.

### Konfiguration
Kunden ønsker at vide hvilke krav, der er til styresystemet og installerede programmer. 
I skal derfor udfærdige en beskrivelse af minimumskrav og en vejledning i hvordan kildekoden compiles, installeres og afvikles. Dette inkluderer en beskrivelse af hvorledes koden importeres fra et git repository.