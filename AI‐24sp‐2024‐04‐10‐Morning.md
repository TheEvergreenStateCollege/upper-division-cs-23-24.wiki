# AI Self-hosting, Spring 2024
2024-04-10 - Week 02 - Morning

[Back to AI Self-Hosting, Spring '24](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Self%E2%80%90Hosting%E2%80%9024sp)

## Neural Network Review

We'll be discussing [these notes from 3Blue1Brown](https://www.3blue1brown.com/lessons/neural-networks) and answering questions from there

* You can think of "neural network" as "graph of nodes in layers"
* Inspired by biological neurons

* Input edges are from "parents", or nodes in earlier layers, that influence us
* Output edges are to "children", or nodes in succeeding layers, that we influence
* Parameters:
  * weights are positive or negative multipliers, or correlation
  * whether a particular parent has positive or negative influence
  * bias is a threshold

<img width="322" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/c5a43f82-71a3-442f-afb8-2806dfa158bc">

Each node in our network is like 

<img width="766" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/f5945e9b-de98-4d5d-a9a1-c96b2a721d70">


## Google Colab

If you have a Google account, you can join this shared notebook to try evaluation math expressions for this class.

https://colab.research.google.com/drive/1E4MfdKbZ8r_fhRewM3Zv5cXLP3iAR0sW?usp=sharing

## Questions to Think About in Small Groups

1. Let's look at these weights and inputs for a single neuron (a neural network of one)

* $w_1 = 2.07$
* $w_2 = -1.51$
* $w_3 = 0.43$
* $b = 10$
* $input1 = a_1 = 23$
* $input2 = a_2 = 105$
* $input3 = a_3 = 211$

Try guessing whether this neural node will "fire", that is, output a positive or negative value by evaluating this formula,
and checking whether it is greater than 0, or less than 0.

$$
w_1 a_1 + w_2 a_2 + w_3 a_3 + b
$$

What about the output after we pass it through a sigmoid function to normalize or "squish" the output for children of this node?

<img width="595" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/ad57e83e-277b-4574-870b-7a56c9530301">



2.

<img width="822" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1d139166-868d-497b-a022-5b591cc7a0e4">

3. If you can access Google Colab, start a new Notebook and try typing the following

<img width="427" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b6879eae-6db4-4915-b95f-6a5e03932d98">

## Preparation for Lab Tomorrow

In lab tomorrow, we'll continue to type and complete the `network.py` Python class and script for running MNIST training.

In particular, we'll need to finish writing our own data loader
https://github.com/3b1b/videos/blob/master/_2017/nn/mnist_loader.py#L72-L80