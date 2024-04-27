<a name="top"></a>
<div align = "center">
<h3>Timothy's Dev Diary</h3>
</div>
<div align = "center">
<h6>Spring 2024 | Student-Originated Software</h6>
</div>

<div align = "center">
<details><summary>Directory :file_folder: </a></summary>
<table>
<tr>
<th>Software Construction</th>
<th>AI Self-Hosting</th>
<th>Operating Systems</th>
</tr>
<tr align = "left"><td>

## [Software Construction](#sc)

- #### [SC Homework #1](#sc-hw-1)
- #### [SC Homework #2](#sc-hw-2)
- #### [SC Homework #3](#sc-hw-3)
- 

</td>
<td>

## [AI Self-Hosting](#ai)

- #### [AI Homework #1](#ai-hw-1)
- #### [AI Homework #3](#ai-hw-3)
- #### [AI Homework $4](#ai-hw-4)
- 

</td>
<td>

## [Operating Systems](#os)

- #### [OS #1](#os-threads)
- #### [OS #2](#os-sched)
- #### [OS #3](#os-mem)
- 

</td>
</tr>
</table>
</details>
</div>

---
***
___

<div align = "center">
<a name="sc"></a>
<h1> Software Construction </h1>

<a name="sc-hw-1"></a>
<details><summary>SC Homework #1</a></summary>
<div align = "left">

#### Completed Git-Tac-Toe with Morgan
#### Rust Book Chapters 1, 2, 3, and 4.
#### Complete Rustlings 00 to 06.

___
</div>
</details>
</div>

<div align = "center">
<a name="sc-hw-2"></a>
<details><summary>SC Homework #2</a></summary>
<div align = "left">

#### Rust Book Chapters 5, 6, and 7.

5. 

6. 

7.

#### Complete Rustlings 07 to 13, quizes 1 to 2.

___
</div>
</details>
</div>

---
***
___

<div align = "center">
<a name="ai"></a>
<h1> AI Self-Hosting </h1>

<a name="ai-hw-1"></a>
<details><summary>AI Homework #1</a></summary>
<div align = "left">

## Human Writing

Read the following article.
* [Unjust Enrichment Lawsuit: Actors' Strike 2023 and Grand Moff Tarkin](https://www.rosieburbidge.com/post/peter-cushing-performers-rights)

> Write a 100 to 200 word response, describing the points of view on both sides of this legal case as you understand it.
Drawing comparisons and contrasts to at least one other, similar news event.

##### Here is the start

___
</div>
</details>
</div>

<div align = "center">
<a name="ai-hw-3"></a>
<details><summary>AI Homework #3</a></summary>
<div align = "left">

> 1. What is connectionism and the distributed representation approach? How does it relate to the MNIST classification
of learning the idea of a circle, regardless of whether it is the top of the digit `9` or the top / bottom of the digit `8`?

### My answer is:

___
> 2. What are some factors that has led to recent progress in the ability of deep learning to mimic intelligent human tasks?

### My answer is:

___
> 3. How many neurons are in the average human brain, versus the number of simulated neurons in the biggest AI supercomputer
described in the book chapter? Now in the year 2024, how many neurons can the biggest supercomputer simulate?
(You may use a search engine or an AI chat itself to speculate).

[Read Chapter 2: Gradient Descent from 3Blue1Brown](https://www.3blue1brown.com/lessons/gradient-descent)
and respond to the questions below in your dev diary entry.

Let's say you are training your neural network on pairs of $(x,y)$, where $x$ is a training datapoint (an image in MNIST)
and $y$ is the correct label for $x$.

### My answer is:

___
> 4. Why does the neural network, before you've trained it on the first input $x$, output "trash", or something that is very far from the corresponding $y$?

[Review this shared Google Colab notebook.](https://colab.research.google.com/drive/1E4MfdKbZ8r_fhRewM3Zv5cXLP3iAR0sW)

### My answer is:

___
> 5. If you have a Numpy array that looks like the following, give its shape as a tuple of maximum dimensions along each axis.

For example `(p,q,r)` is a tensor of third rank, with `p` along the first dimension (which "2D layer"), `q` "rows" in each "2D layer", and `r` "columns" in each "row". 

```
[[[1,2,3,4],
  [5,6,7,8],
  [9,10,11,12]]
]
```

Assume your neural network in `network.py` is created with the following layers

```
net = Network([7,13,2])
```

### My answer is:

___
> 6. What is the list of shapes of the `self.weights` and `self.biases` members in the constructor of `Network`?
Because these are lists of Numpy matrices, the different elements can have different shapes, so your answer will have a slightly different form.

Your answer should look like a list of tuples, such as

```
[ (1,2), (3,4), (5,6) ]
```

which means a list of three shapes, the first has 1 row of 2 columns each, the second has 3 rows of 4 columns each,
and the last has 5 rows of 6 columns each.

### My answer is:

___
> 7. From the notes, answer this question ordering the given outputs in terms of the cost function they give out.

<img width="775" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b7a7562f-e910-4184-b58b-18678094a8cb">

### My answer is:

___
> 8. What is the effect of changing the learning rate (the Greek letter $\eta$ "eta") in training with SGD?

[Read the hiker analogy by Sebastian Raschka, related to our outdoor hill-climbing activity](https://sebastianraschka.com/faq/docs/gradient-optimization.html)

### My answer is:

___
> 9. Why is the word "stochastic" in the name "stochastic gradient descent", and how is it different than normal gradient descent?

### My answer is:

___
## Programming MNIST Classifier in Python

## Human Writing: Paul McMillin Guest Speaker, ChatGPT and Hallucination

[Pre-Class Reading](https://indira.arcology.builders/paul-mcmillin-chatgpt-pre-reading.pdf)
[Slides](https://indira.arcology.builders/paul-mcmillin-chatgpt-slides.pdf)

### Human Prompt:

AI chat models are primarily trained from web crawls (automated mass retrievals of data) from websites that may include Wikipedia, social media platforms that don't require logins like X (formerly known as Twitter), and paywall protected sites like the New York Times and academic journals. Correlations that appear between words, including emotional tone as interpreted by humans, from these training sources is more likely to be included in the chat model and to appear in generated text.

This chat model is similar to the weights and biases (the parameters) that we are training in our MNIST handwritten digit classifier. In fact, GPTs like ChatGPT include multiple neural networks in their architecture that work very similar in principle.

In a Dev Diary entry, write a response addressing the following questions and tying them together with thoughts on how you currently view AI chat alongside other tools for learning.

(These are related but different from the discussion questions brought up during the guest seminar).

1. Respond to the prompt in the slides.

```
How do the essays hang together? Is
4’s essay, which responds to exactly the
same prompt, an improvement on that
of 3.5? What do you think of ChatGPT
as a student writer? Would you want
to use ChatGPT (or other AI) for an
assignment like this? If you did, how
would you use it? For a first draft? To
help edit a first draft you wrote
yourself? Would you just submit
ChatGPT’s version as is, maybe ‘making
it your own’ a bit by changing a few
words or adding a few things of your
own? If you would use ChatGPT in any
way, would you do that merely for
convenience, or do you think it would
contribute to your development as a
thinker and academic writer?”
```

> 1. What is framing and the "standard story" in terms of journalism?

[System prompts are a technical feature that allow you to steer or pre-condition your interaction with an AI chat.](https://github.com/mustvlad/ChatGPT-System-Prompts?tab=readme-ov-file)

### My answer is:

___
> 2. How does journalistic framing relate to system prompts?

### My answer is:

___
> 3. How does the "standard story" relate to the kinds of information that is likely to be expressed by AI chat systems like ChatGPT?

### My answer is:

___
> 4. How can research assistance for a critical essay be connected to using AI chat to learn technical topics or for assistance with programming languages?

### My answer is:

___
#### Here is my paragraph response.

___
</div>
</details>
</div>

<div align = "center">
<a name="ai-hw-4"></a>
<details><summary>AI Homework #4</a></summary>
<div align = "left">

> Question 0. In this equation, match the symbols with their meaning:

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

### My answer is: [A-3][B-4][C-1][D-2]

___
> Question 1. Calculate the cost of this "trash" output of a neural network and our desired label of the digit "3"

<img width="739" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e5e36add-d601-4084-a24a-3101025975c6">

### My answer is: The cost of this output is the sum of the squares of differences between the actual output and the desired output which is 3.3585

___
> Question 2. Suppose we are feeding this image forward through our neural network and want to increase the classification of it as the digit "2"

<img width="535" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/433087d8-34ae-4e58-89b8-e2e0f49af6d7">

Answer this question about decreasing the cost of the "output-2" node firing

<img width="814" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/2b90162f-bcc2-4a30-9314-adab331eb69c">

### My answer is:  Increase the bias associated with the digit-2 neuron and decrease the biases associated with all the other neurons.

___
> Question 3. What does the phrase "neurons that fire together wire together" mean in the context of increasing weights in layer in proportion to how they are activated in the previous layer?

<img width="765" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b86e050e-de59-4825-bba4-b050a9054f28">

### My answer is: The phrase “Neurons that fire together wire together” comes from the way neurons react and are strengthened when firing together.

___
> Question 4. The following image shows which of the following:

<img width="793" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/41f1c9ca-79cd-4275-be6e-e650c2569f9c">

* changes to the weights of all the neurons "requested" by each training data
* changes to the biases of all the neurons "requested" by each training data
* changes to the activations of the previous layer 
* changes to the activation of the output layer

In addition to the answer you chose above, what other choices are changes that backpropagation can actually make to the neural network?

### My answer is: The image shows changes to the weights of all the neurons "requested" by each training data. Other choices that are changes to the neural network would include changes to the bias and activations as well as the amount of layers.

___
> Question 5. In the reading, calculating the cost function delta by mini-batches to find the direction of steepest descent is compared to a

* a cautious person calculating how to get down a hill
* a drunk stumbling quickly down a hill
* a cat leaping gracefully down a hill
* a bunch of rocks tumbling down a hill

What is the closest analogy to calculating the best update changes $\nabla C$ by mini-batches?

* passing laws by electing a new president and waiting for an entire election's paper ballots to be completely counted
* asking a single pundit on a television show what laws should be changed
* asking a random-sized group of people to make a small chance to any law in the country, repeated $n$ times, allowing a person the possibility to be chosen multiple times
* making a small change to one law at a time chosen by random groups of $n$ people, until everyone in the country has been asked at least once

### My answer is: The closest analogy is the fourth option makes the most sense. This would mean incremental updates for each mini-batch. This will be making a small change to one law at a time chosen by random groups of people until everyone in the country has been asked at least once.

___
> Question 6. If each row in this image is a mini-batch, what is the mini-batch size?

<img width="568" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/bf06c357-2529-4708-8e9c-1b1f37504c65">

Remember in our MNIST `train.py` in last week's lab, the mini-batch size was 10.

### My answer is:  The mini-batch size is based on the last column of data or the complete training set. For this image, there are 12 numbers in each row and the last row also has 12 numbers. This means that there are 12 mini batches.

___
### Backpropagation Calculus
[3Blue1Brown Chapter 4: Backpropagation Calculus](https://www.3blue1brown.com/lessons/backpropagation-calculus)

___
>Question #1. For our neural network with layers of [784, 100, 10], what is the size (number of elements) of the (cost function changes) matrix below:

<img width="254" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/9015c1d6-b8a4-4fdf-a1bf-7dca5b9ba637">

Answer the question again for this smaller neural network

<img width="719" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/df4f85be-6276-4323-920d-271d666b55f7">

### My answer is: 100 is the size or number of elements. 

___
> Question #2

<img width="311" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/89b8692d-8036-4644-b299-54171b4bcdf8">

* Symbols

  A. $a^{(L-1)}$

  B. $\sigma$

  C. $b^{L}$

  D. $w^{L}$

  E. $a^{(L)}$

* Meanings

 i. Activations from the previous layer

 ii. Bias of the current layer

 iii. Activations of the current layer

 iv. Sigmoid, or squishing function, to smooth outputs to the 0.0 to 1.0 range

 v. Weights from the previous layer to this neuron

### My answer is:

___
> Question 3. In this tree diagram, we see how calculating the final cost function at the first training image 0 $C_0$ is dependent on
the activation of the output layer $a^(L)$. In turn, $a^{(L)}$ is dependent on the weighted output (before the sigmoid function)
$z^(L)$, which itself depends on the incoming weights $w^{(L)}$ and activations $a^{(L-1)}$ from the previous layer and the bias
of the current layer $b^{L}$

<img width="673" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/a804c48a-295f-484b-842b-7dac2a7a2f7d">

What is the relationship of this second, extended diagram to the first one?

<img width="366" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1aabfe70-e8d2-4cd1-b812-8562fb532f3c">
 
Choices (choose all that apply)

1. There is no relationship
2. The bottom half of the second diagram is the same as the first diagram
3. The second diagram extends backward into the neural network, showing a previous layer $L-2$ whose outputs the layer $L-1$ depends on.
4. The second diagram can be extended further back to layer $L-3$, all the way to the first layer $L$
5. The first diagram is an improved version of the second diagram with fewer dependencies
6. Drawing a path between two quantities in either diagram will show you which partial derivatives to "chain together" in calculating $\nabla C$

### My answer is:

___
## Human Writing

Use the questions below to choose a topic about AI ethics.

* Consider the Warren Buffett voice cloning demonstration.
  * How does this compare to the [unjust enrichment lawsuit against the estate of the actor Peter Cushing in the Week 01 reading](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Homework%E2%80%9001#human-writing)?
  * [$25million lost in AI-generated video call fraud](https://arstechnica.com/information-technology/2024/02/deepfake-scammer-walks-off-with-25-million-in-first-of-its-kind-ai-heist/)
  * What safeguards if any should govern the right to voice clone actors or public figures from freely available recordings on the internet?
* What thoughts or feelings do you have right now, before hearing your synthesized voice?
  * Should you have the right to synthesize your own voice? What are possible advantages or misuses of it?
  * Photographs, video and audio recordings are technologies that changed the way we remember loved ones who have died.
    * Should family members have the right to create AI simulated personalities of the deceased?
    * If generative AI allows us another ay to interact with a personality of a person in the past, how does this compare with historical re-enactors, or movies depicting fictional events with real people?


#### Here is my paragraph response

___
</div>
</details>
</div>

---
***
___

<div align = "center">
<a name="os"></a>
<h1> Operating Systems </h1>

<a name="os-threads
***
"></a>
<details><summary>OS Threads</a></summary>
<div align = "left">

#### [ostep Repo](https://github.com/remzi-arpacidusseau/ostep-code/tree/master)
#### [ostep homework Repo](https://github.com/remzi-arpacidusseau/ostep-homework/tree/master)
#### Ran p1.c, p2.c, p3.c, p4.c - Introduction to fork() and exec()
#### Introduction to pipe()

___
</div>
</details>
</div>

<div align = "center">
<a name="os-sched"></a>
<details><summary>OS Schedules</a></summary>
<div align = "left">

#### Ran scheduler.py - Introduction to response time and turnaround time
#### Ran mlfq.py - Introduction to MLFQ scheduler
___
</div>
</details>
</div>


<div align = "center">
<a name="os-mem"></a>
<details><summary>OS Memory</a></summary>
<div align = "left">

#### Ran free and pmap commands - Introduction to displaying memory information and memory usage
___
</div>
</details>
</div>

---
***
___

<div align = "center">
<a name="extra"></a>
<h1> Extras </h1>
<details><summary>Commands</a></summary>
<div align = "left">
<h3>    * Terminal *    </h3>

```
    - cargo build
    - cargo run
```
```
    - sudo chown -R gitpod:gitpod /opt/.cargo/
```

<h3>    * Git *    </h3>

```
    git status
    git add .(or * for all files)
    git commit -m "<description of your changes>"

    # Checkout and create a new branch for your work
    git checkout -b <name>-<date>
    git status
    git add <changed_or_new_files>
    git commit -m "<describe changes>"
    git push -u origin <name-<date>
```
</div>
</details>
</div>
___


---
***
___

[:arrow_up: Back to top](#top)