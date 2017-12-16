En type konkurrerende nettverk. Inputlag og konkurrerende lag. Uovervåket læring.

Det konkurrerende laget er organisert som et n-dimensjoalt forbundet nettverk. Vanlige organiseringer er linje (1-dimensjon) og gitter (2 dimensjoner). 

Noden med vekter som ligner mest på input vinner og endrer sine vekter for å "ligne mer" på inputmønsteret. Den tar også "med seg" nabonoder som også får litt av den samme endringen. 

Alpha og naboskap kan avta lineært eller eksponensielt etter antall iterasjoner.

Vinner er den som har vekter som ligner mest på input: <img src="https://latex.codecogs.com/gif.latex?\left&space;\|&space;\overrightarrow{X}&space;-&space;\overrightarrow{W_{c}}&space;\right&space;\|&space;=&space;\underset{i}{min}(\left&space;\|&space;\overrightarrow{X}&space;-&space;\overrightarrow{W_{i}}&space;\right&space;\|)" title="\left \| \overrightarrow{X} - \overrightarrow{W_{c}} \right \| = \underset{i}{min}(\left \| \overrightarrow{X} - \overrightarrow{W_{i}} \right \|)" />

Vektendring: <img src="https://latex.codecogs.com/gif.latex?\Delta&space;w_{ji}&space;=&space;\left\{\begin{matrix}&space;\alpha(x_{i}-w_{ji})&space;\textup{,&space;hvis&space;enhet&space;i&space;tilhorer&space;}&space;N_{c}&space;\\&space;0&space;\textup{&space;ellers}&space;\end{matrix}\right." title="\Delta w_{ji} = \left\{\begin{matrix} \alpha(x_{i}-w_{ji}) \textup{, hvis enhet i tilhorer } N_{c} \\ 0 \textup{ ellers} \end{matrix}\right." />