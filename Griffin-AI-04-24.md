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


***

## Ethics

Training a model on a public figure's voice is concerning because it could be used to imitate that person. There are many reasons why this is problematic, but I'll just list a few:
* someone could frame someone with a crime using their fake voice. I.e. create fake evidence.
* additionally someone could use someone's voice to spread propaganda. I.e. this leader said this, this leader said that, etc.

### Ethics Discussion:
* How does this compare to the "unjust enrichment" lawsuit against the estate of the actor Peter Cushing above?

The case with Peter Cushing seems pretty tame compared to the many nefarious things that people can do with this technology. I actually am excited about the possibility of bringing back dead voices to create new things. For me I can see myself use this technology to create Skyrim mods. Obviously I don't have money to hire the original voice actors, so this technology allows me to create additional voice lines using the original voices.

* What concerns does it bring up for you, if any?
I'm concerned how technology like this could be used to imitate world leaders to create propaganda. I've heard stories that the president of Ukraine had their likeness used to spread lies in Russia.

* You can try recording your voice for a few minutes and do zero-shot voice cloning in the lab. What thoughts or feelings do you have right now, before hearing your synthesized voice?
It feels weird putting my voice out there. Not bad, but strange to think other people might hear my voice, and might even use it too

* Should you have the right to synthesize your own voice? What are possible advantages or misuses of it?
Yeah totally, it's your voice. 

* Photographs, video and audio recordings, and now possibly holograms are changing the way we remember loved ones who have died.
If generative AI allows us another way to interact with a personality of a person in the past, how does this compare with historical re-enactors, or movies depicting fictional events with real people?
Either way it's impossible to know if they actually said something. However I'm sure that people will be tricked because they aren't aware of this technology. Often TV and interviews are already edited in ways to manipulate the intent of the speakers. 

* How many epochs did this job run? (In MNIST, we started with 30 by default)
1000

* How many audio files were in the input training set? <br>
100

-What would it be for audio training?
* What is the length of typical input training examples?
avg audio length: 47043.49 (bytes?)





