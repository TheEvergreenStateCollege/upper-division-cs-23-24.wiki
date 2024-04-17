
This homework has three parts

* [Technical reading and dev diary](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Homework%E2%80%9001/_edit#ai-technical-reading)
* [Programming MNIST classifier in Python]()
* [Human writing and dev diary]()

## AI Technical Reading

[Read pages 12 through 26 of the Deep Learning book](https://www.deeplearningbook.org/contents/intro.html)

Connect three paragraphs in your reading with the 3Blue1Brown Notes and with the Mike Nielsen chapter 1 notes.

[Read Chapter 2: Gradient Descent from 3Blue1Brown](https://www.3blue1brown.com/lessons/gradient-descent)

Attempt and discuss the following questions in [a dev diary entry](). Be sure to include screenshots and code blocks
to illustrate your point.

Let's say you are training your neural network on pairs of $(x,y)$, where $x$ is a training datapoint (an image in MNIST)
and $y$ is the correct label for $x$.

1. Why does the neural network, before you've trained it on the first input $x$, output "trash", or something that is very far from the corresponding $y$?

[Review this shared Google Colab notebook.](https://colab.research.google.com/drive/1E4MfdKbZ8r_fhRewM3Zv5cXLP3iAR0sW)

2. If you have a Numpy array that looks like the following, give its shape as a tuple of maximum dimensions along each axis.

For example `(p,q,r)` is a tensor of third rank, with `p` along the first dimension (which "2D layer"), `q` "rows" in each "2D layer", and `r` "columns" in each "row". 

```
([[1,2,3,4],
  [5,6,7,8],
  [9,10,11,12]]
)
```

Assume your neural network in `network.py` is created with the following layers

```
net = Network([7,13,2])
```

3. What is the shape of the `self.weights` and `self.biases` members in the constructor of `Network`?
Use the same shape notation as in the previous question.

4. From the notes, answer this question ordering the given outputs in terms of the cost function they give out.

<img width="775" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b7a7562f-e910-4184-b58b-18678094a8cb">

5. What is the effect of changing the learning rate (the Greek letter $\eta$ "eta") in training with SGD?
