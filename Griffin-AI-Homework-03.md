https://www.deeplearningbook.org/contents/intro.html

1. What is connectionism and the distributed representation approach? How does it relate to the MNIST classification of learning the idea of a circle, regardless of whether it is the top of the digit 9 or the top / bottom of the digit 8?

connectionism is what deep learning used to be called. The distributed representation approach is an approach to classification where something is classified based on the matching features it has. An example from the reading: "animals become intelligent when many of their neurons work together. So for the example of an 8 and a 9, the neurons that make up the first circle would fire for both, however, the neurons they don't share would also fire affecting the next layers. 


2. What are some factors that has led to recent progress in the ability of deep learning to mimic intelligent human tasks?

* the amount of training data has increased
* the algorithms were too computationally costly, at the time

3. How many neurons are in the average human brain, versus the number of simulated neurons in the biggest AI supercomputer described in the book chapter? Now in the year 2024, how many neurons can the biggest supercomputer simulate? (You may use a search engine or an AI chat itself to speculate).

humans: ~86 billion
computers: 10-1000?

it says that computers won't catch up till around 2050


***

Gradient Descent -- 

https://www.3blue1brown.com/lessons/gradient-descent

Cost function: a value that describes the difference between the expected output and the output that we get. A higher cost function means that our output is vastly different than our expected output. In this way, we can see how far off our models are.
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/cd8f5a3a-bdbc-4ccf-8adb-bee36c8409ce)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/bbb00df8-dd58-4979-94ad-4be7b475636b)

We want to reduce our cost function, i.e. to find an input that finds the minima output. 

to do this, take an input and find the slope. If the slope is negative, then shift the input to the right (increase it), and if the slope is positive shift to the left. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/e187c114-0f41-455b-9077-8f19fe616cef)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/bb70e2cc-6387-488a-bec1-eac93ac6b7fc)


However, even if you find the minima point, it isn't guaranteed to be the lowest valley.
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/04343fa8-53ab-48be-b192-2daf35ea41e5)

Backpropagation -- 

Stocastic Gradient Descent -- 

4. a network takes time to learn. Its weights and biases will be unadjusted to begin with. Without training data to adjust it, the network has no idea how to categorize inputs.

5. (1, 3, 4)

6. 