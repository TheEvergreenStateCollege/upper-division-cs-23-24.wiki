## AI HW 1

These instructions seem to just say, make this directory in the repo. Ok? done. Maybe the link is broken?

The reading: 

Ok, so, where do I even start. I don't think this quandary is one of AI or ML but one of death and its importance in life. Which makes this a pretty fun conversation to have. Life as we know it is finite. While we get closer and closer to making that less true it's foundational to the evolution of life and is consequentially influential on how society acts. This starts to demonstrate how technology is developing faster then society can handle. This is true for much of human history. Id like to point out the ever loved example of how primitive firearms influenced japan. There is also a good star trek episode that has a similar idea of introducing imbalance in the societal churning of a primitive planet with tech they are not ready for. But on an even smaller scale, the refining of bronze and the influence it had on tools. Those things all took time to propagate. But nothing can spread faster then something digital thanks to the internet. So with that in mind. How is that related to Death? For something to propagate it needs something to propagate through. Like how waves propagate through water. Or how a virus might transfers from person to person. Ideas do a similar thing and that kinda what leads to change. There is a bit of a catch though. Because life is intentionally volatile, people are not great at changing. A human who lives forever cannot over time sprout wings. I guess as I am not a biologist I don't technically know that but I feel like its a safe enough assumption. But just as we cannot sprout wings its hard to make room for new actors, new ideas, new technology, ideology, etc, if the current thing is left unchanged. So in that sense, death is necessary. phoenix from the ashes or whatever cliche thing you would prefer. Now, what does that mean for star wars? There is probably some, minimal threshold where it starts to matter. The issue we probably care to avoid is just using the same actors over and over again to make the rest of all films thus killing the need for actors and it would be a shame to kill off any form of art. Maybe it would make new avenues instead. Who am I to say. But there is only so much time. Hopefully that makes enough sense. 

## AI HW 3 (no 2?)



## AI HW 4 (I guess?) 

#### Question 0. In this equation, match the symbols with their meaning:

<img width="714" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/50dc3927-93db-479c-91cc-82e56675cc8d">

* Symbols

  A. $\sigma$ iii. Sigmoid, or squishing function, to smooth outputs to the 0.0 to 1.0 range?

  B. $w_i$  iv. Weights from the previous layer to this neuron

  C. $a_i$ i. Activations from previous layer

  D. $b$ ii. Bias of this neuron, or threshold for firing

* Meanings (what even are meanings)

#### Question 1.

Calculate the cost of this "trash" output of a neural network and our desired label of the digit "3"
<img width="739" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e5e36add-d601-4084-a24a-3101025975c6">

3.3585

#### Question 2.

Suppose we are feeding this image forward through our neural network and want to increase the classification of it as the digit "2"

<img width="535" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/433087d8-34ae-4e58-89b8-e2e0f49af6d7">

I think, we increase the bias for 2 and decrease for all. However I would expect that we adjust accordingly to how the input registured wrongly. (how the arrows in this image point). But I guess not. 

Answer this question about decreasing the cost of the "output-2" node firing

<img width="814" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/2b90162f-bcc2-4a30-9314-adab331eb69c">

#### Question 3.

What does the phrase "neurons that fire together wire together" mean in the context
of increasing weights in layer $L$ in proportion to how they are activated in the previous layer $a_L$ ?

<img width="765" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b86e050e-de59-4825-bba4-b050a9054f28">

Its my understanding that the whole way this works in biology is that its the familiar pathings that get reinforced over time. Same deal. Were reinforcing the paths. That's how we identify things.  


## AI HW 05
OK questions for stuff. 

1, What is the difference between a GPT and an LLM? Are the terms synonymous?
  * pretty sure there not. GPT is a methodology LLM is more a categorization of a result. I think. 

2,  Labeled training pairs of questions and answers, in the model of "InstructGPT" are most similar to which of the following?
  * OK, so. I don't think there's really much of a difference between A B C and D other then stack overflow and... somewhat, Quora, have some means of quality control that is directly correlative to relevance. 

It might be worth looking into Grices maxims for speech to explain that more. 

3, The GPT architecture in the paper "Attention is All You Need" was originally designed for which task
  * C, English to German. which is probably fairly tricky. 

4, How many layers of neural networks is considered "deep learning" in the Rashka text?
  * more then just one hidden layer. sense it adds, ya know.. depth. 

5, Is our MNIST classifier a deep learning neural network by this definition?
  * technically it has more then one hidden layer soooo yea? technically?

6, For each statement about how pre-training is related to fine-tuning for GPTs:
  * A), Pre-training is usually much more expensive and time-consuming than fine-tuning.
     * True, Starting from nothing is harder. What would it even take for this to not be true. 
  * B), Pre-training is usually done with meticulously labeled data while finetuning is usually done on large amounts of unlabeled or self-labeling data.
    * This seems like a generalization without a clause so I want to say false based on that alone. However, I feel its also false with the clause of "Larger".
  * C), A model can be fine-tuned by different people than the ones who originally pre-trained a model.
    * True, Assuming acssess to the original. Data is still data.
  * D), Pre-training is to produce a more general-purpose model, and fine-tuning specializes it for certain tasks.
    * While fine tuning is, I dont think pre training is 100% every time for more general purposes. 
  * E), Fine-tuning usually uses less data than pre-training.
    * Well yea, your building off of something. But It again isn't necessarily the case. 
  * F), Pre-training can produce a model from scratch, but fine-tuning can only change an existing model.
    * cant fine tune nothing. pre-training would mean, before training. I hope. 
7, GPTs work by predicting the next word in a sequence, given which of the following as inputs or context?
  * A),
  * B),
  * C),
  * D),
  * E),
