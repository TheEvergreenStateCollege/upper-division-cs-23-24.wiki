![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0429f7bb-1539-4740-a326-2268d5f57a52)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3de1bd18-bfbe-4c7a-96ae-515dcad5e8a6)

add context tokens to tokenizer (unknown word and end of text):
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/5db60e67-982e-4770-82e2-ecd040eacca2)


pip install tiktoken to use for byte pair encoding (2.5)
byte pair encoding handles unknown words by breaking them down into sub words which might be in the vocabulary?
Byte pair encoding builds a vocabulary by iteratively merging frequent sub words into words


Dataloader: <br>
used to fetch the input-target pairs <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a4982512-94b2-4bf1-b68c-3c28258cdf4c) <br>
we create the above target pairs using a sliding window approach, in other words the input is x and the target is x + 1 where x is the first token in a sample.

**context size** is the size of our sample, i.e. the number of tokens

the data loader iterates over the input dataset, and returns the inputs and targets as pytorch tensors, which can be thought of as multi dimensional arrays: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f927b117-1627-4b1b-b917-2e2ccd669e3b)<br>
-note there is one tensor for inputs, and one tensor for targets

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/41e52621-ecdc-44bc-9653-7c0e1220b370)<br>

Okay, so embeddings are a vector--like a real long vector with a ton of dimensions (elements). These vectors are input into the model as input. I'm still not clear on what each element in the vector represents, and how to create the final embedding.


### Training
I'm running gpt_train.py using python gpt_train.py train, but it only runs part of the first epoch. The furthest I got was step 000005 in the first epoch before it terminates--usually it only makes it to step 0000000.

<img width="610" alt="Screen Shot 2024-06-21 at 10 53 53 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/49691c5f-6aba-441d-a304-3ccaedc8790f">

<img width="213" alt="Screen Shot 2024-06-21 at 10 57 06 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f0c88d5f-96ba-4ed7-a20d-81c4662dd619">

The number of epochs is good so it can't be that.

I've tried using three different datasets.

I'm wondering if it's a memory issue and is just running out of memory <br>
so I used the command htop to monitor Gitpod's resources while running the program: <br>
<img width="478" alt="Screen Shot 2024-06-21 at 11 26 30 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/be25d5ce-0512-4203-904e-f88171f99f87">

the CPU maxes out, but the memory sticks around 50% <br>
I don't think the memory would be a problem then, but the CPU could. I don't have access to a better computer at the moment, but I'd like to rerun this on a different computer to see if the problem is the CPU.
