
This homework has three parts

* [Technical reading and dev diary](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Homework%E2%80%9001/_edit#ai-technical-reading)
* [Programming MNIST classifier in Python]()
* [Human writing and dev diary]()

## AI Technical Reading

[Read pages 1 through 11 of the Deep Learning book](https://www.deeplearningbook.org/contents/intro.html)

[Read and solve exercises from 3blue1brown's Chapter 1: What is a neural network?](https://www.3blue1brown.com/lessons/neural-networks#title)
* [The Structure of a Neural Network](https://www.3blue1brown.com/lessons/neural-networks#the-structure-of-a-neural-network)
* [Neurons](https://www.3blue1brown.com/lessons/neural-networks#neurons)
* [The Hidden Layers](https://www.3blue1brown.com/lessons/neural-networks#the-hidden-layers)
* [Why Use Layers?](https://www.3blue1brown.com/lessons/neural-networks#why-use-layers)

Answer the following questions in a dev diary entry wiki page, [linked to from your personal dev diary](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries).

1. Draw a hand-drawn digit in the first demo box and click "check digit".
2. Click on several of the input nodes (in the first layer) and see a corresponding pixel light up yellow on your input hand-drawn digit.
   * If you had to guess, describe in English one possible connection between nodes and pixels.
3. Click on several of the hidden nodes (in the second layer) and see two images pop up, one with all red/blue pixels, and one masked to just your hand-written digit.
   * If you had to guess, describe in English what the two images might mean.
   * See the incoming edges light up between your selected nodes and the input nodes in the first layer.
     * What does a bright blue edge mean in terms of the numerical weight on that edge? Is it less than zero, greater than zero, or equal to zero?
     * What does a bright red edge mean in terms of the numerical weight on that edge? Is it less than zero, greater than zero, or equal to zero?
     * Answer the above questions for a slightly blue or slightly red edge.
4. Click on your hand-drawn digit to reset the demo, and draw a new digit.
   * Click on some hidden nodes (in the second layer). Do you think the color (weight) of these edges are the same as from your previous hand-drawn digit?
   * Reset the demo and draw another hand-drawn digit to test your theory.
   * Whether it's the same or different, describe in English why this is the case.
   * Conceptually, what would the author of this website have to do
5. Reset the demo and draw a digit to be as ambiguous as possible (for example, halfway between a 4 and a 9).
   * Run the network forward to check the digit. See if you can get a halfway gray color between two or more output nodes (in the last layer), indicating equal (un)certainty.
   * What would you do in this case, if you needed this network to classify the digit definitely? (e.g. if you work for the U.S. Postal Service)
6. A machine learning model is trained from data, like a binary executable file is compiled from source files.
   * In what ways could this be a valid analogy? Consider this prediction:
     * if i give you a binary executable program which doesn't need the internet to run (for example, a tic-tac-toe game), and you airgap yourself from the internet, do you have everything you need to run the game?
     * if I give you an ML model and all input images that I need to have classified on the same computer, and you airgap yourself from the internet, do you have everything you need to classify the input images?
   * Name some differences in this analogy; that is, how is an ML model trained from data different than a compiled binary file?

<img width="315" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1f5503a2-9188-48c7-a1c2-dee3568e5a1d">

## Python Programming MNIST Classifier

[Read Chapter 1 of Mike Nielsen's Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/chap1.html)

Don't worry if you don't understand all the details at first. We will be using *progressive reading*,
where we read a difficult work multiple times, each time collecting questions in English, writing experiments in Python,
trying, and then repeating until we can answer our own questions.

We will be using Python and the same software setup as in Software Construction:
* a GitPod workspace
* your own laptop with VSCode or your favorite editor

Clone the class monorepo is you are working on your own laptop.

```
git clone git@github.com:TheEvergreenStateCollege/upper-division-cs.git
```

or change to your local repo if you've already cloned it and update

```
cd <repo_dir>
git branch # make sure you are on main
git pull
```

Create and change to the following directory in the class monorepo

```
mkdir -p ai-24sp/assignments/<your_github_username>
cd ai-24sp/assignments/<your_github_username>
```

Type the Python code character-for-character into this directory.
According to our [Git Workflow]():
* Add, commit, checkout a personal branch, push, and create a Pull Request asking for feedback from one of your classmates.

## Human Writing

To complement our technical work on understanding how to build an AI,
what it can do, and details of the programming language and mathematics, we are at a liberal arts institution.

We want to connect what we're learning about artificial intelligence to better understand what it means to be human.

These include topics such as creativity, rhetoric, debate, politics, governance, ethics, sociology, and art.

Read the following article.
* [Unjust Enrichment Lawsuit: Actors' Strike 2023 and Grand Moff Tarkin](https://www.rosieburbidge.com/post/peter-cushing-performers-rights)

Write a 100 to 200 word response, describing the points of view on both sides of this legal case as you understand it.
Drawing comparisons and contrasts to at least one other, similar news event.

Add this as a dev diary entry wiki page, [linked to from your personal dev diary](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries).