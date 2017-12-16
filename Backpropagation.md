Arbitrary number of layers and nodes. Sums input for every node like perceptron, but uses an activation function with the sum as input to decide the activation. Thus activation of every node is a float and must be rounded in output layer. Uses supervised learning.

Must decide:
* Number of layers
* Number of nodes er layer
* Alpha
* Momentum
* Activation function

***

### Activation functions:

Sigmoidal function: <img src="https://wikimedia.org/api/rest_v1/media/math/render/svg/9537e778e229470d85a68ee0b099c08298a1a3f6"/>

ReLU (there are different versions of this, like noisy and leaky, but this is the strait one): <img src="https://wikimedia.org/api/rest_v1/media/math/render/svg/bb2c32931fad595832c8e66f2f73760ebcbc0096"/>

Hyperbolic tangent: <img src="https://wikimedia.org/api/rest_v1/media/math/render/svg/4f1b5f1173b93d23c64a0d3508028f8649a5a14e"/>

***
When learning, the network has two phases: forward- and backward flow. Forward flow is when it sets the input pattern and calculates activation in every hidden layer until output layer. Backward flow is done after a computation in two parts: calculating errors and correcting weights. 

### Calculating error:  
Method depends on layer. But involves the derivative of the activation function f which is different depending on chosen function.

For output layer: <img src="https://latex.codecogs.com/gif.latex?\delta_{j}&space;=&space;(t_{j}-a_{j})f'(S_{j}))" title="\delta_{j} = (t_{j}-a_{j})f'(S_{j}))" />

For hidden layer:<img src="https://latex.codecogs.com/gif.latex?\delta_{j}&space;=&space;\sum_{k}^{ }\delta_{k}w_{kj}(f'(S_{j}))" title="\delta_{j} = \sum_{k}^{}\delta_{k}w_{kj}(f'(S_{j}))" />

### Weight correction:
Weight change:
<img src="https://latex.codecogs.com/gif.latex?\Delta&space;w_{ji}&space;=&space;\alpha&space;\delta_{j}&space;a_{i}" title="\Delta w_{ji} = \alpha \delta_{j} a_{i}" />

For every timestep t :
<img src="https://latex.codecogs.com/gif.latex?w_{ji}(t&plus;1)&space;=&space;w_{ji}(t)&space;&plus;&space;\Delta&space;w_{ji}(t&plus;1)&space;&plus;&space;\beta&space;\Delta&space;w_{ji}(t)" title="w_{ji}(t+1) = w_{ji}(t) + \Delta w_{ji}(t+1) + \beta \Delta w_{ji}(t)" />