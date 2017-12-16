# Hopfield nettverk

## Konseptuelt

Et hopfield nettverk er en måte å modellere et _assosiativt minne_. Et assosiativt minne er en måte å lagre data på slik at man kan hente dem ut igjen ved hjelp av bare en liten bit av dataen. Tenk på hvordan du selv husker hendelser ved hjelp av sanseinntrykk. Assosiativt minne er derfor ofte omtalt som en modell på hvordan minnet i hjernen vår fungerer.

Hopfield finner output ved å finne det nærmeste lokale minimum i nettverket:

![Assosiativt minne](https://github.com/meliposen/Neural-networks-and-advanced-algorithms/blob/master/wiki/resources/Assosiativt-minne.png)


## Matematisk

Et hopfield nettverk er en komplett graf, dvs. at alle noder er koblet sammen med alle andre noder. Hver kant mellom noder har en forutbestemt vekt, og symmetriske kanter har samme vekt (kant A->B har samme vekt som kant B->A).
