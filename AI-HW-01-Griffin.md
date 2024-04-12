# AI HW 01
Griffin Loiselle


***
## AI Technical Reading

Representation Learning -- complex, abstract ideas, can be divided into pieces. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/fbfc89b1-846a-4eb4-88af-412390e2d683)


***
## Python Programming MNIST Classifier

### Perceptron:
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/32a71107-fb0f-438d-9014-fa8b88c95895)
* neurons -- each neuron has a threshold. If the sum of inputs into a neuron exceeds its threshold, then the neuron outputs a 1. Else it outputs a 0. <br>
* perceptron -- a network of neurons. It has layers of neurons, whose output feeds into the next layer. 
* weights -- determines the importance of each input
* bias -- determines how difficult it is for a neuron to fire. How does it do this?

1. A perceptron can represent NAND gates
2. NAND gates can compute any logical function (universal computation)
3. because NAND gates are universal for computation, and a perceptron can represent NAND gates, the perceptron also is universal for computation.
4. i.e. a perceptron is a new form of NAND gate, however it also has the capability to learn

How does a perceptron learn? <br>
-by adjusting weights, i.e. overtime, the importance of inputs are adjusted overtime. <br>



