# Konkurrerende læring
Består av inputlag og konkurrerende lag som er fullt forbundet.

Hver enhet i det konkurrerende laget spesialiserer seg på en gruppe av møstre som er like. Prøver å finne clustre av inputmønstre. 

Styrken til et konkurrerende nettverk er at det er en enkel mønsterklassifikator og kan lett utvides og gjøres til en modul i større nettverk.

For hver input aktiveres den noden som har størst input sum, alle andre er null. 

Kun vektene til vinnernoden fra aktive inputnoder endres etter formelen:
<img src="https://latex.codecogs.com/gif.latex?\Delta&space;w_{ji}&space;=&space;\alpha(\frac{a_{i}}{m}-w_{ji})" title="\Delta w_{ji} = \alpha(\frac{a_{i}}{m}-w_{ji})" />

Krav til at summen av vektene for hver node alltid er null. Summen av alle vektendringer er alltid lik 0, dette skjer automatisk pga vektformelen. Men vi må tenke over at initielle vekter følger kravet.

# Lateral inhibitering

Inhibiterende konkurranse er lik konkurrerende lag, men utvelgelsen av vinneren skjer ved at hver node inhibiterer alle andre og eksiterer seg selv i flere tidssteg helt til kun en node gjenstår med noe aktivering.

I lateral inhibitering eksiterer hver node seg selv og sine naboer, og inhibeter de noder som er langt unna. Nærhet defineres ved en "meksikansk-hatt"-funksjon.