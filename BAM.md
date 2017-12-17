# BAM-nettverk

Et BAM-nettverk (Bidirectional Associative Memory) (recurrent network) minner om et [Hopfield nettverk](https://github.com/meliposen/Neural-networks-and-advanced-algorithms/wiki/Hopfield). Forskjellen er at i et BAM-nettverk bruker vi 2 lag som begge påvirker hverandre. Man når et resultat når lagene finner et ekvilibrium, det vil si to tilstander som forsterker hverandre/ikke forandrer seg. Hvert nevron er koblet til alle andre nevroner i det motsatte laget.

Vektene fra lag X til lag Y kan kalles for matrisen W, og da blir vektene fra lag Y til lag X W transponert.

## Algoritme

0. Initialiser alle vektene til å være 0.
1. For hvert input, gjenta steg 2-6. 
2. 1. Presenter input-mønsteret til lag X.
   2. Presenter input-mønsteret til lag Y.
3. Så lenge nettverket ikke har konvergert fortsett med stegene 4-6.
4. 