### AI Homework Week 4
_Link to [original assignment](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Homework%E2%80%9004)_
***
3Blue1Brown Chapter 3: Backpropagation

<details>
  <summary> <b>Question 0</b>.   
In this equation,<b>match</b> the _symbols_ with their meaning:
</summary>
<br>
<uL>
 <li style="list-style-type: none;"> A.<b>$\sigma$ --> iii. Sigmoid, or squishing function, to smooth outputs to the 0.0 to 1.0 range?</b>  </li>
 <li> B.<b>$w_i$ --> iv. Weights from the previous layer to this neuron</b>  </li>
<li>  C.<b>$a_i$ --> i. Activations from previous layer</b>  </li>
<li>  D.<b>$b$ --> ii. Bias of this neuron, or threshold for firing</b> </li>
</ul>
</details>



<details>
  <summary><b>Question 1</b> Calculate the cost of this "trash" output of a neural network and our desired label of the digit "3"</summary>
<br>
<b>Answer:</b> 3.3585
</details>


<details>
  <summary><b>Question 2.</b> Suppose we are feeding this image forward through our neural network and want to increase the classification of it as the digit "2". Answer this question about decreasing the cost of the "output-2" node firing:
</summary>
<br>
<b>B: Increase the bias associate with the digit-2 neuron and decrease the bias associated with all the other neurons.</b>
</details>

<details>
  <summary><b>Question 3.</b> What does the phrase "neurons that fire together wire together" mean in the context of increasing weights in layer $L$ in proportion to how they are activated in the previous layer $a_L$ ?
</summary>
<br>
During back-propagation, weight values are adjusted according to how significantly they correctly impacted the resulting nodes. All of the weight contributors to a node that matches the target will experience the most significant value increase
</details>
<details>
  <summary><b>Question 4</b> The following image shows which of the following...:</summary>
<br>

* <b>changes to the weights of all the neurons "requested" by each training data</b>
* changes to the biases of all the neurons "requested" by each training data
* changes to the activations of the previous layer 
* changes to the activation of the output layer

In addition to the answer you chose above, what other choices are changes that backpropagation can actually make to the neural network?

* <b>changes to the biases of all the neurons "requested" by each training data</b>

<b>Reasoning: the activation function doesn't change, but the bias values are reevaluated with the weights.</b>

</details>


<details>
  <summary><b>Question 5A.</b> In the reading, calculating the cost function delta $\nabla C$ by mini-batches to find the direction of steepest descent is compared to a...</summary>

Selected answer in <b>bold</b>.
* a cautious person calculating how to get down a hill
*<b>a drunk stumbling quickly down a hill</b>
* a cat leaping gracefully down a hill
* a bunch of rocks tumbling down a hill
  
</details>

<details>
  <summary><b>Question 5B.</b> What is the closest analogy to calculating the best update changes $\nabla C$ by mini-batches?</summary>

* passing laws by electing a new president and waiting for an entire election's paper ballots to be completely counted
* asking a single pundit on a television show what laws should be changed
* asking a random-sized group of people to make a small chance to any law in the country, repeated $n$ times, allowing a person the possibility to be chosen multiple times
* <b>making a small change to one law at a time chosen by random groups of $n$ people, until everyone in the country has been asked at least once</b>
  
</details>
<details>
  <summary> <b>Question 6</b>. If each row in this image is a mini-batch, what is the mini-batch size? Remember in our MNIST `train.py` in last week's lab, the mini-batch size was 10...</summary>
<br>
Answer:<b>12</b>
  
</details>

### Backpropagation Calculus

<details>
  <summary> <b>Question #1.</b> For our neural network with layers of [784, 100, 10], what is the size (number of elements) of the c (cost function changes) matrix below:  </summary>   
<br>
(784*100) + (100*10) = 79400 weights
(100) + (10) = 110 biases
79400 + 110 =<b>79510 elements</b>

_Answer the question again for this smaller neural network:_

(   )-w1-> (    ) -w2-> (    ) -w3-> (    ) 

NN with layers: [1, 1, 1, 1]
(1*1) + (1*1) + (1*1) = 3 weights
(1) + (1) + (1) = 3 bias nodes
3 + 3 =<b>6 elements</b>

</details>
<details>
 <summary> <b>Question #2.</b> Match the following symbols to their definitions. </summary>
<br>
<ul> 
  <li>A. $a^{(L-1)}$ =<b>i. Activations from the previous layer</b></li>
  <li>B. $\sigma$ = <b>iv. Sigmoid, or squishing function, to smooth outputs to the 0.0 to 1.0 range</b></li>
  <li>C. $b^{L}$ =<b>ii. Bias of the current layer</b></li>
  <li>D. $w^{L}$ = <b>v. Weights from the previous layer to this neuron</b></li>
  <li>E. $a^{(L)}$ = <b>iii. Activations of the current layer</b></li>
<ul>
</details>

<details>
 <summary> <b>Question #3</b> In this tree diagram, we see how calculating the final cost function at the first training image 0 $C_0$ is dependent on the activation of the output layer $a^(L)$. In turn, $a^{(L)}$ is dependent on the weighted output (before the sigmoid function) $z^(L)$, which itself depends on the incoming weights $w^{(L)}$ and activations $a^{(L-1)}$ from the previous layer and the bias of the current layer $b^{L}$. What is the relationship of this second, extended diagram to the first one? Choices: (choose all that apply)
</summary>
<br>
Answers marked in <b>bold</b>
<ul>
<li>1. There is no relationship   </li>
<li><b>2. The bottom half of the second diagram is the same as the first diagram</b>   </li>
<li><b>3. The second diagram extends backward into the neural network, showing a previous layer $L-2$ whose outputs the layer $L-1$ depends on.</b> </li>   
<li><b>4. The second diagram can be extended further back to layer $L-3$, all the way to the first layer $L$</b>    </li>
<li>5. The first diagram is an improved version of the second diagram with fewer dependencies </li>   
<li><b>6. Drawing a path between two quantities in either diagram will show you which partial derivatives to "chain together" in calculating c</b>   </li>
</ul>
</details>

### Human Writing 
...

:books: [return to diary homepage...](Morgan-Dev-Diary) :book:
