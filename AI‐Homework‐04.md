# AI Self-Hosting, Spring 2024
Homework 04

## Reading and Questions

### Backpropagation Overview

[3Blue1Brown Chapter 3: Backpropagation](https://www.3blue1brown.com/lessons/backpropagation)

After reading the chapter, attempt an answer to these questions in a dev diary entry.

#### Question 0. In this equation, match the symbols with their meaning:

<img width="714" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/50dc3927-93db-479c-91cc-82e56675cc8d">

* Symbols

  A. $\sigma$

  B. $w_i$

  C. $a_i$

  D. $b$

* Meanings

 i. Activations from previous layer

 ii. Bias of this neuron, or threshold for firing

 iii. Sigmoid, or squishing function, to smooth outputs to the 0.0 to 1.0 range?

 iv. Weights from the previous layer to this neuron


#### Question 1.

Calculate the cost of this "trash" output of a neural network and our desired label of the digit "3"
<img width="739" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e5e36add-d601-4084-a24a-3101025975c6">

#### Question 2.

Suppose we are feeding this image forward through our neural network and want to increase the classification of it as the digit "2"

<img width="535" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/433087d8-34ae-4e58-89b8-e2e0f49af6d7">

Answer this question about decreasing the cost of the "output-2" node firing

<img width="814" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/2b90162f-bcc2-4a30-9314-adab331eb69c">

#### Question 3.

What does the phrase "neurons that fire together wire together" mean in the context
of increasing weights in layer $L$ in proportion to how they are activated in the previous layer $a_L$ ?

<img width="765" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b86e050e-de59-4825-bba4-b050a9054f28">

#### Question 4.

The following image shows which of the following:

<img width="793" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/41f1c9ca-79cd-4275-be6e-e650c2569f9c">

* changes to the weights of all the neurons "requested" by each training data
* changes to the biases of all the neurons "requested" by each training data
* changes to the activations of the previous layer 
* changes to the activation of the output layer

In addition to the answer you chose above, what other choices are changes that backpropagation can actually make to the neural network?

#### Question 5.

In the reading, calculating the cost function delta $\nabla C$ by mini-batches to find the direction of steepest descent is compared to
a 

* a cautious person calculating how to get down a hill
* a drunk stumbling quickly down a hill
* a cat leaping gracefully down a hill
* a bunch of rocks tumbling down a hill

What is the closest analogy to calculating the best update changes $\nabla C$ by mini-batches?

* passing laws by electing a new president and waiting for an entire election's paper ballots to be completely counted
* asking a single pundit on a television show what laws should be changed
* asking a random-sized group of people to make a small chance to any law in the country, repeated $n$ times, allowing a person the possibility to be chosen multiple times
* making a small change to one law at a time chosen by random groups of $n$ people, until everyone in the country has been asked at least once

#### Question 6.

If each row in this image is a mini-batch, what is the mini-batch size?

<img width="568" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/bf06c357-2529-4708-8e9c-1b1f37504c65">

Remember in our MNIST `train.py` in last week's lab, the mini-batch size was 10.

### Backpropagation Calculus

[3Blue1Brown Chapter 4: Backpropagation Calculus](https://www.3blue1brown.com/lessons/backpropagation-calculus)

#### Question #1

For our neural network with layers of [784, 100, 10], what is the size (number of elements) of the $$\nabla C$$ (cost function changes)
matrix below:

<img width="254" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/9015c1d6-b8a4-4fdf-a1bf-7dca5b9ba637">

Answer the question again for this smaller neural network

<img width="719" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/df4f85be-6276-4323-920d-271d666b55f7">

#### Question #3



#### Question #2

<img width="311" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/89b8692d-8036-4644-b299-54171b4bcdf8">

* Symbols

  A. $\sigma$

  B. $w_i$

  C. $a_i$

  D. $b$

* Meanings

 i. Activations from the previous layer
 ii. Bias of this neuron, or threshold for firing

 iii. Activations of the current layer

 iv. Sigmoid, or squishing function, to smooth outputs to the 0.0 to 1.0 range

 v. Weights from the previous layer to this neuron

#### Question 3.

In this tree diagram, we see how calculating the final cost function at the first training image 0 $C_0$ is dependent on
the activation of the output layer $a^(L)$. In turn, $a^{(L)}$ is dependent on the weighted output (before the sigmoid function)
$z^(L)$, which itself depends on the incoming weights $w^{(L)}$ and activations $a^{(L-1)}$ from the previous layer and the bias
of the current layer $b^{L}$

<img width="673" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/a804c48a-295f-484b-842b-7dac2a7a2f7d">

What is the relationship of this second, extended diagram to the first one?

<img width="366" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1aabfe70-e8d2-4cd1-b812-8562fb532f3c">
 
Choices (choose all that apply)

A. There is no relationship
B. The bottom half of the second diagram is the same as the first diagram
C. The second diagram extends backward into the neural network, showing a previous layer $L-2$ whose outputs the layer $L-1$ depends on.
D. The second diagram can be extended further back to layer $L-3$, all the way to the first layer $L$
E. The first diagram is an improved version of the second diagram with fewer dependencies
F. Drawing a path between two quantities in either diagram will show you which partial derivatives to "chain together" in calculating $\nabla C$

#### Question 4.

## Human Writing

[Read/listen Part I of an interview of David Deutsch by Naval Ravikant and Brett Hall](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Reading%E2%80%90Deutsch%E2%80%90Files%E2%80%90I)

Write a response to this piece of 500 words or more.
Use any of the questions below to guide your thinking or react against them.

* Form and describe a potential philosophy of AI use. When and in what contexts might you choose to use AI in your own life?
  * Are there any principles that led you to choose this personal policy?
  * Are there specific examples of situations that have guided your choices for or against?
  * What is David Deutsch's apparent philosophy of AI use? How have his thoughts affected your policy if at all?
* What is creativity?
  * What is David Deutsch's apparent definition of creativity, or some anti-definitions? 
  * Is it necessary for AIs to be creative in order to be considered intelligent? Why or why not?
  * Is creativity important? Why or why not?
    * Expand your answer above to include both your own personal preferences and circumstances, as well as within human society as a whole.
  * Are there any negative effects of creativity or creative freedom? Why or why not?
  * What is a specific example from your own life, or history, that exemplifies creativity to you?

Write your response as a dev diary entry wiki page, [linked to from your personal dev diary](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries).