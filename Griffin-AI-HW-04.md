## Backpropagation

* we want to reduce the cost function. Cost function is the difference between the expected and the actual output, for each output, squared. <br>

Backpropagation is an algorithm to compute the negative gradient (towards the minima).

Example: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/54baa74d-8516-407b-9303-2ca1bd914b40) <br>
-notice that the cost is calculated for each output, and the total cost is the sum of all costs. 

Updating Output Activations:
we can't update output activations directly, but we can update the weights and biases. Additionally, if an output neuron is way off, then we want to make greater adjustments than if it is only a little ways off.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f601b3bb-8850-4772-8e16-f575027ec30c) <br>
-note it lists change the activations from the previous layer as an avenue, however this can only be done through changes to the weights and biases. 

### Changing Bias:
for the example output of 2 we would want to increase the biases of edges associated with 2, and decrease the biases associated with all the other neurons. 
-I'm having a hard time understanding why this works, but a way I can visualize this is to imagine the layer before the output layer. Go through the neurons one at a time. If a neuron is associated with 2 increase its bias; if it is not, decrease its bias. This is done for each sample.

### Changing Weights:
weights have differing levels of influence based on their input neurons <br>
-importantly increasing a weight connected to a powerful input neuron has a larger influence on the cost function.

### Changing Activations:
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/14bbf59e-9ddc-4e8e-ad6b-1d706c1c16af)




**Gradient Descent** is a way to reduce the cost function (find the minima). Remember that the cost function is the difference between expected output and the actual output.

### Stochastic Gradient Descent vs. (batch) Gradient Descent:
in stochastic gradient descent weights and biases are updated after each training example

whereas in (batch) gradient descent, the weights and biases are updated after the entire set of training data. 


### Backpropagation summed up:
we find a cost function based on the outputs vs. the expected outputs. Now we know that we want to adjust each output neuron. For each neuron we can adjust the weights and biases that are associated with them. This cycle continues recursively through each layer of the network

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/cd3b0e85-6af0-4978-a46b-ad9e40a421cc) <br>