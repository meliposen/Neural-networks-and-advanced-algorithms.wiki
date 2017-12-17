# Hopfield nettverk

## Konseptuelt

Et hopfield nettverk er en måte å modellere et _assosiativt minne_. Et assosiativt minne er en måte å lagre data på slik at man kan hente dem ut igjen ved hjelp av bare en liten bit av dataen. Tenk på hvordan du selv husker hendelser ved hjelp av sanseinntrykk. Assosiativt minne er derfor ofte omtalt som en modell på hvordan minnet i hjernen vår fungerer.

Det finnes to typer assosiativt minne: **auto** og **hetero**. Auto-assosiativt minne er når er når data kan bli hentet ut ved hjelp av en liten bit av det - f.eks. at man assosierer bitene _**110**_ med <em>**110**</em>1001. Hetero-assosiativt minne er når man data blir mappet over til noe annet - altså at outputen er annerledes fra inputen.

Hopfield finner output ved å finne det nærmeste lokale minimum i nettverket:

![Assosiativt minne](https://github.com/meliposen/Neural-networks-and-advanced-algorithms/blob/master/wiki/resources/Assosiativt-minne.png)


## Matematisk

Et Hopfield nettverk er en komplett graf, dvs. at alle noder er koblet sammen med alle andre noder. Hver kant mellom noder har en _**forutbestemt**_ vekt, og symmetriske kanter har samme vekt (kant A->B har samme vekt som kant B->A). Det er denne symmetrien som gjør at nettverket konvergerer mot et resultat. En oppdatering i et Hopfield nettverk skjer asynkront, på lik linje med biologiske system.

Hvert nevron har en vektet inputsum gitt ved ![Input sum per node](http://latex.codecogs.com/gif.latex?S_{j}&space;=&space;\sum&space;a_{i}&space;w_{ji}). Output fra en node blir beregnet på vanlig måte: 
<img src="http://latex.codecogs.com/gif.latex?x_{j}=&space;\begin{Bmatrix}&space;1,&space;if&space;\:&space;S_{j}&space;\geq&space;0\\&space;0,&space;if&space;\:&space;S_{j}&space;<&space;0&space;\end{Bmatrix}" title="x_{j}= \begin{Bmatrix} 1, if \: S_{j} \geq 0\\ 0, if \: S_{j} < 0 \end{Bmatrix}" />.

Hvert nevron får en gitt aktivering (input). Et nevron oppdateres om gangen og oppdateringene er asynkrone. Oppdateringen fortsetter frem til en stabil tilstand er nådd. Man kan enten oppdatere nevronene i tur, eller velge en tilfeldig nevron for hver oppdatering - dvs. det er vilkårlig hvilken nevron man skal oppdatere hver gang.

**Tilstanden** i et Hopfield nettverk kan blir beskrevet av en energi-funksjon. Den totale energien av noder i et energi-landskap kan bli beskrevet av <img src="http://latex.codecogs.com/gif.latex?E&space;=&space;-\frac{1}{2}\sum&space;\sum&space;\left&space;(&space;w_{ji}a_{i}&space;\right&space;)&space;a_{j}" title="E = -\frac{1}{2}\sum \sum \left ( w_{ji}a_{i} \right ) a_{j}" />. Når man oppdaterer nettverket vil den totale energien synke ned til et minimum, lokalt eller globalt. Når den ikke lenger synker er nettverket i en stabil tilstand.

## Vektene i et Hopfield nettverk

Vektene i et Hopfield nettverk er forhåndsbestemt. De er satt basert på de inputene vi vil at nettverket skal lagre. Dette blir gjort ved hjelp av <img src="http://latex.codecogs.com/gif.latex?w_{ji}&space;=&space;\sum&space;(2ap_{i}-1)&space;(2ap_{j}-1)" title="w_{ji} = \sum (2ap_{i}-1) (2ap_{j}-1)" />.
En gitt vekt er da altså summen av alle mønstrene som skal bli lagret. Legg merke til at <img src="http://latex.codecogs.com/gif.latex?2x-1\in&space;\left&space;\{&space;0,1&space;\right&space;\}" title="2x-1\in \left \{ 0,1 \right \}" />.

Når to noder er forskjellige, altså 1 og -1, så vil resultatet bli -1. ellers vil resultatet bli 1 (enten (-1)(-1) eller (1)(1)).

## Svakheter ved hopfield nettverk

 - Man kan få falske resultater, dvs. resultater som ikke originalt er lagret i nettverket.
 - Et lagret mønster er representert som en minimums-punkt. Et lagret mønster med et dypere minimum vil bli valgt oftere enn et mønster med et ikke like dypt minimum.

For å kompensere for disse svakhetene foreslo Hopfield at vi bruker denne formelen for å beregne forandring av vektene: <img src="http://latex.codecogs.com/gif.latex?\Delta&space;w_{ji}=-\epsilon&space;(2ap_{j}-1)(2ap_{i}-1),&space;0&space;<&space;\epsilon&space;\ll&space;1" title="\Delta w_{ji}=-\epsilon (2ap_{j}-1)(2ap_{i}-1), 0 < \epsilon \ll 1" />.

Dersom to mønstre er ortogonale, dvs. at kryssproduktet mellom dem er 0, så kan man få til en eksakt tilbakekalling (side 21  i lecture6).

Man kan maksimalt lagre opp til <img src="http://latex.codecogs.com/gif.latex?0.15&space;*&space;N" title="0.15 * N" /> mønstre i et Hopfield nettverk, hvor N er antall noder. Dette har blitt vist ved hjelp av eksperimentasjon. For et bipolart Hopfield nettverk kan maksimum antall forskjellige tilstander lagret være <img src="http://latex.codecogs.com/gif.latex?\frac{N}{2}log_{2}N" title="\frac{N}{2}log_{2}N" />.