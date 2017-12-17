# Counter propagation

Prinsipp: Man kan kombinere flere forskjellige typer nettverk for hvert lag istedenfor å bare bruke en paradigme for hele nettverket.

Kombinasjon av et Kohonen-lag og et Grossberg-lag.

De viktigste anvendelsesområdene er:
* Mønsterklassifisering
* Funksjonsapproksimering
* Statistisk analyse
* Datakomprimering

Counterpropagation fungerer best når mønstrene er tett "clustret" i distinkte grupper.

Man har to lag - et topp lag, Grossberg, og et skjult lag, Kohonen. Det skjulte Kohonen laget utfører uovervåket læring med konkurrerende enheter. Et inputmønster blir presentert for nettverket og det skjulte laget summerer input og konkurrerer om hvilken enhet som responderer best. Denne enheten representerer en klassifikasjonskategori for inputmønsteret. Den aktiverer så et mønster i topplaget som da blir output til nettverket.

Så det skjulte laget fungerer som en "sorterer" av inputdataen for topplaget som skal prøve å gi et resultat. Det er topplaget som trenes, husk at kohonen fungerer som et unsupervised nettverk.