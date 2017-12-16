# Hopfield nettverk

## Konseptuelt

Et hopfield nettverk er en måte å modellere et _assosiativt minne_. Et assosiativt minne er en måte å lagre data på slik at man kan hente dem ut igjen ved hjelp av bare en liten bit av dataen. Tenk på hvordan du selv husker hendelser ved hjelp av sanseinntrykk. Assosiativt minne er derfor ofte omtalt som en modell på hvordan minnet i hjernen vår fungerer.

Hopfield finner output ved å finne det nærmeste lokale minimum i nettverket:

![Assosiativt minne](https://github.com/meliposen/Neural-networks-and-advanced-algorithms/blob/master/wiki/resources/Assosiativt-minne.png)


## Matematisk

Et Hopfield nettverk er en komplett graf, dvs. at alle noder er koblet sammen med alle andre noder. Hver kant mellom noder har en _**forutbestemt**_ vekt, og symmetriske kanter har samme vekt (kant A->B har samme vekt som kant B->A). Det er denne symmetrien som gjør at nettverket konvergerer mot et resultat. En oppdatering i et Hopfield nettverk skjer asynkront, på lik linje med biologiske system.

Hvert nevron har en vektet input sum gitt ved ![Input sum per node](http://latex.codecogs.com/gif.latex?S_{j}&space;=&space;\sum&space;a_{i}&space;w_{ji}). Output fra en node blir beregnet på vanlig måte: 
<img src="http://latex.codecogs.com/gif.latex?x_{j}=&space;\begin{Bmatrix}&space;1,&space;if&space;\:&space;S_{j}&space;\geq&space;0\\&space;0,&space;if&space;\:&space;S_{j}&space;<&space;0&space;\end{Bmatrix}" title="x_{j}= \begin{Bmatrix} 1, if \: S_{j} \geq 0\\ 0, if \: S_{j} < 0 \end{Bmatrix}" />.

Hvert nevron får en gitt aktivering (input). Et nevron oppdateres om gangen og oppdateringene er asynkrone. Oppdateringen fortsetter frem til en stabil tilstand er nådd. Man kan enten oppdatere nevronene i tur, eller velge en tilfeldig nevron for hver oppdatering - dvs. det er vilkårlig hvilken nevron man skal oppdatere hver gang.

**Tilstanden** i et Hopfield nettverk kan blir beskrevet av en energi-funksjon. Den totale energien av noder i et energi-landskap kan bli beskrevet av <img src="http://latex.codecogs.com/gif.latex?E&space;=&space;-\frac{1}{2}\sum&space;\sum&space;\left&space;(&space;w_{ji}a_{i}&space;\right&space;)&space;a_{j}" title="E = -\frac{1}{2}\sum \sum \left ( w_{ji}a_{i} \right ) a_{j}" />. Når man oppdaterer nettverket vil den totale energien synke ned til et minimum, lokalt eller globalt. Når den ikke lenger synker er nettverket i en stabil tilstand.
