Det første nevrale nettverk.
Enkel struktur med kun 2 lag.
Supervised learning.
Kan klassifisere lineært separerbare mønstre.

Sum av input til outputnode j:
<img src="http://latex.codecogs.com/gif.latex?S_{j}&space;=&space;\sum_{i=1}^{n}a_{i}w{ji}" title="S_{j} = \sum_{i=1}^{n}a_{i}w{ji}" />

Vektendring for outputnode j:
<img src="http://latex.codecogs.com/gif.latex?w{ji}=w{ji}&plus;\alpha&space;\left&space;(&space;t_{j}-x_{j}&space;\right&space;)a_{i}" />

root-mean-square (RMS):
<img src="http://latex.codecogs.com/gif.latex?e&space;=&space;\sqrt{&space;\frac{&space;\sum_{p}^{&space;}&space;\sum_{j}^{&space;}&space;\left&space;(&space;t_{jp}&space;-&space;x_{jp}&space;\right&space;)^{2}&space;}&space;{N_{p}N_{0}}}"/>