## AI Homework 1
The High Court is set to determine an unjust enrichment case concerning the resurrection of the actor Peter Cushing in the film Rogue One. The case has been brought by Tyburn Film Productions, which argues that it has the right to block or restrict others from resurrecting Cushing according to an agreement made in 1993. Cushing appeared in Star Wars (1977) as the Grand Moff Tarkin and was resurrected as the same character in Rogue One (2016). The defendants claim they had the right to resurrect him under a 1976 agreement with his production company and/or that they acquired that right under an agreement in 2016.

To me, the cases were more of telltale case about concerning the rights of who owns the character and the jurisdiction along the filming right. On one side, a company called Tyburn Film Productions, says that they should have control over the rights of the actor, while the others claim that they were only using him per an agreement back in 1976. It steps into a grey area related to the law of performer's rights, which the judge commented on 2 specific areas where she said the law is “not entirely settled”, competing analysis of Regulation 31 of the Copyright and Related Rights Regulations 1996 and arguments at the edges of the scope of unjust enrichment in multi-party or indirect situations. To me, I don't know much about the law but I know that the use of CGI to revive dead actors was not very uncommon as it has been done in the past. 3 years before this event (counting the release date of Rogue One), Paul Walker died inside his own Porsche as a passenger, shocking the industries and fans of Fast and Furious around the world. At the time of his death, the filming of Fast and Furious 7 hasn't finished yet. So to fill out the missing role and make a tribute to him, the director has to rewrite some parts of the stories and recruit his 2 other brothers as stand-ins, which could also involve using CGI for the matter. To me, the movie did justice and made a great tribute to a long-living legend that influenced many people on car culture.

## AI Homework 3
I work with Torsten for this one
1. What is connectionism and the distributed representation approach? How does it relate to the MNIST classification of learning the idea of a circle, regardless of whether it is the top of the digit 9 or the top/bottom of the digit 8?

Connectionism is the study of how the neurons in a neural network connect, i.e. how they work together. Distributed representation is a way of encoding information in a system where each input is represented by many features, and each feature is involved in the representation of many possible inputs. I think that the way it relates to the classification is mainly about the distributed representation, where the circle in the pixel screen can be represented by multiple edges, that on their own represent multiple features in one input and can be spread on many possible inputs

2. What are some factors that have led to recent progress in the ability of deep learning to mimic intelligent human tasks?

A factor that has led to recent progress in the ability of deep learning to mimic intelligent human tasks is the growth of neural network learning and the availability of higher-end, strong computational hardware. Compared to around 10 years ago, the chip that we regard as old or less powerful became the most powerful back then with the Nvidia Geforce GTX era GPU and the release of Intel Core I5 chips (Correct me if I'm wrong). Compared with today's systems, the training of AI using reinforcement learning and neural networks become a much less complicated task, with chips that can count epochs of training in a matter of seconds, which leads to larger networks that can now achieve higher accuracy on more complex tasks. This is makes sense correlates somewhat to Moore's law regarding the number of transistors double every 2 years

3. How many neurons are in the average human brain, versus the number of simulated neurons in the biggest AI supercomputer described in the book chapter? Now in the year 2024, how many neurons can the biggest supercomputer simulate? (You may use a search engine or an AI chat itself to speculate).

The average human brain contains around 86 billion neurons. Current supercomputers has the capabilities of doing a much larger amount of computation with some of the largest AI supercomputers are capable of simulating tens of billions of neurons

Let's say you are training your neural network on pairs of (x,y), where x is a training datapoint (an image in MNIST) and y is the correct label for x.

4. Why does the neural network, before you've trained it on the first input x, output "trash", or something that is very far from the corresponding y?

It's mostly because our model is not trained, it was just using random weights and biases assigned. It hasn't been told how to separate

5. If you have a Numpy array that looks like the following, give its shape as a tuple of maximum dimensions along each axis.
For example (p,q,r) is a tensor of third rank, with p along the first dimension (which "2D layer"), q "rows" in each "2D layer", and r "columns" in each "row".
[[[1,2,3,4],
  [5,6,7,8],
  [9,10,11,12]]
]

(2, 3, 4)

Assume your neural network in network.py is created with the following layers

net = Network([7,13,2])

6. What is the list of shapes of the self.weights and self.biases members in the constructor of Network? Because these are lists of Numpy matrices, the different elements can have different shapes, so your answer will have a slightly different form.
Your answer should look like a list of tuples, such as
[ (1,2), (3,4), (5,6) ]
which means a list of three shapes, the first has 1 row of 2 columns each, the second has 3 rows of 4 columns each, and the last has 5 rows of 6 columns each.

[(13,7),(2,13)]

7. From the notes, answer this question ordering the given outputs in terms of the cost function they give out.

D > C > A > B

8. What is the effect of changing the learning rate (the Greek letter "eta") in training with SGD?

Increasing the learning rate will create bigger steps and quicker to find the minimum. But with a high risk of missing a better minimum in the gradient descent. Lowering the learning rate mitigate this but it takes a longer time

9. Why is the word "stochastic" in the name "stochastic gradient descent", and how is it different than normal gradient descent?

Stochastic means randomly determined, something akin of a pseudo-random. Stochastic gradient descent means the gradient is computed using a random example or position. It's better because with randomize finding, it can converge to the gradient descent quicker.

### Human Writing