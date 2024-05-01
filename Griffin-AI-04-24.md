04/24

## Review of Gradient Descent

What is gradient descent and stochastic gradient descent?

weights are updated after each epoch. How much a weight changes is calculated and then added to the current weight, i.e. updating the weight: <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/aec13b10-dd65-4952-8777-ea0eb58f7032)

Example of gradient descent: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/40fc5a23-a060-48b7-8e24-ca22dcad8f27)
the slopes are determined by a cost function. We want to find the minima, aka the smallest input that matches the function. <br>
The learning rate determines how far we step each time. <br>

**Stochastic Gradient Descent**
-the cost function of gradient descent is based on the complete training set--it takes a single step after each pass over of the training set; because of this we often call it batch gradient descent, and it can be slow with large datasets. <br>
Stochastic Gradient Descent however updates weights after each sample. <br>

How is the learning rate determined? Is it updated during runtime? <br>
in adaptive learning rate the rate is decreased over time. <br>


***


## Finetuning

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/aa357fe0-45a6-4267-8918-989aa6d6e0b0)

