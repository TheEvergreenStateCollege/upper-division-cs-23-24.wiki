Starting this wiki page to add entries. Stay tuned for more edits. 

## 11-APR-2024
**Reading Response:**

This article was centered around the idea of whether or not AI image generation is ethical/permissible to use for someone posthumously. Arguments can, and have been made for either side. With the idea that one is preservation, and the other is falsifying things that that person did not do in actuality. 

While I find the technology to do these things fascinating, I do think it raises an ethical dilemma; if we can digitally reconstruct a person, and program their moves and words as a digital animation, where it looks virtually indistinguishable from the person in real life, this can be used as a manipulation tactic. 

Of course one can say that this is actually preservation of a person, and having them digitally reconstructed is almost a way of keeping them alive forever. Immortalised in a digital monument of sorts.

There really seems to be a fine line, between preservation, and exploitation in this case. 


## 25-APR-2024
**AI Ethics Questions:**

Ethics around digital voice reconstruction are always a tricky topic. Obviously, if someone give explicit consent and/or is compensated, it should be 100% allowed to clone someones voice.  It's when they don't give explicit consent that it could become an issue. 
I don't think it is ethical to synthesise someone else's voice without direct consent, but I also don't think that it is ethical to legally regulate this. 
When it comes to these digital tools, I honestly do not believe that it is ever ethical to over regulate what someone can do with technology, so obviously I believe that everyone should have the right to clone their own voice, and within a grey area, the right to clone any voice. 

This idea is in a paradox for me, because I think there are controversial and unethical ideas on both sides. 


**AI Voice Training Notes:**

We (@faulkdf and @dawsonwhi) used a ~5 minute audio clip of me talking. I read the first few paragraphs of _Moby Dick_. The output audio was clear and understandable, but I was maybe somewhat relived to hear that it didn't quite sound like me. It certainly sounded like an adult male, about 20-30 years old with a Pacific Northwestern American accent, but it wasn't an exact copy of me. I was impressed that our clip sounded as good as it did, seeing that I only gave it about 5 minutes of data to work with. 
This Lab didn't change my ethical ideas about this, I still have mixed feelings about synthesising voices, but I enjoyed trying to clone mine. 
One thing I would like to better understand, is are there diminishing returns on how much data you fine-tune/train the model with? Does it get to a point where more data isn't helpful? Or is more data always better?

## 4-MAY-2024

_This is AI HW 3 that I actually started a while ago, just now got around to adding it here:_

### AI HW 3: 

**AI Tech Reading:**

1: Connectionism is a theory that says complex ideas emerge from interconnected networks of simple parts.In MNIST, this means recognising patterns like circles in different digits, like the top of 9 or the top/bottom of 8, by learning to identify features like curves and lines spread across the network. This typically helps a neural network generalise its understanding of what it knows. 

2: One of the biggest things that has been a big influence on deep learning recently is computer infrastructure, (both hardware and software) has improved immensely in the last few years. The increased dataset sizes has also had a profound effect. 

3: According to Fig. 1.11, humans have on average 10^11 neurones, whereas, according to the same figure GoogLeNet had between 10^6 and 10^7 neurones simulated.  Today, I asked OpenAI’s chatGPT, and I conducted a regular search query. chatGPT wouldn’t give me a straight answer, it would just resort back to Petaflops achieved by various super computers. My google query found a result saying that sometime this year, a computer called “DeepSouth” will boot up, and be capable of “228 trillion synaptic operations per second” (Source: https://www.newscientist.com/article/2408015-supercomputer-that-simulates-entire-human-brain-will-switch-on-in-2024/)
I was having a lot of trouble finding a number for currently used neural networks, as all of the sources claimed different numbers were the biggest. 

4: The reason for this behaviour lies in the fact that the neural network has not yet been trained to recognise patterns in the input data and make accurate predictions. Before training, the network's parameters are essentially random, so its output is unrelated to the input data. As training progresses and the network learns from the data, its predictions gradually become more accurate and start to resemble the true labels.

5: The shape tuple for the neural network's input is (7, 13, 2).

6: I think this is right: 
self.weights:
Shape between the first and second layers: (13, 7)
Shape between the second and third layers: (2, 13)
self.biases:
Shape for the biases in the first layer: (13, 1)
Shape for the biases in the second layer: (2, 1)

7: I could not get the image to load in any browser I tried, therefore I could not complete this question. 

8: Changing the learning rate can have a whole array of changes to a neural network, such as the convergence speed, which can lead to faster convergence, but if the learning rate is too high it can overshoot the target. 

9: The term "stochastic" in "stochastic gradient descent" refers to the fact that the gradient used to update the model parameters is estimated using a single randomly chosen data point from the training set, rather than using the entire dataset as in traditional gradient descent.

**Human Writing:**

1: Slide Prompt: ChatGPT can be a very useful tool, but as it currently stands, it is a very advanced autocorrect. It is not inherently intelligent, and cannot generate writing better than a well researched and informed human.  It can, however, generate something somewhat decent, within seconds. When ChatGPT was in the news and people were really impressed/scared of its capabilities, I reused some old essay prompts from when I was completing my associates degree, and compared its result to mine (that I got a good grade on). Predictably the result was not better. But it was still impressive that it generated something legible in seconds.  ChatGPT has been very useful to me for some automation and styling for both code and documents. I have used it for style guides when writing in markdown, and I have asked it to attempt to make my code more streamlined with better formatting. 
ChatGPT is, a useful tool, that can be adapted to many uses. But in the end it is that; a tool. It will not replace humans in its current state. 

2: Framing in journalism refers to the way in which news stories are presented to the audience, emphasising certain aspects while downplaying or omitting others. It involves selecting certain facts, themes, or interpretations to shape the audience's perception of an issue or event.

3: System Prompts are essentially journalistic framing for an LLM. They are designed to steer the AI in a specific direction to accomplish a goal under specific pretences. 

4: If I understand the question correctly, the “standard story” is so prevalent in our media, that this is going to be the primary thing an AI is trained on. LLMs can only be a reflection of the information we give them. So naturally when you might ask one to give you a story, it will print out something with the “standard story” sort of arc. 

5: Research assistance powered by an AI assistant can be useful in interpreting a human command, and finding sources and explaining concepts. I feel like it can be used as a tool to boost productivity, but it can also be relied on too heavily and cause the writing quality to suffer. If used correctly it can be a very useful tool. 
