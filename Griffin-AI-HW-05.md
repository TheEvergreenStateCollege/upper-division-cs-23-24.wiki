https://canvas.evergreen.edu/courses/6250/assignments/119406

## Chapter 1 notes:
LLMs utilize the **transformer** architecture, which allows them to pay selective attention to different parts of the input when making predictions

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1a937eaf-39c5-4ac3-a329-dfce9f76c999)


Artificial Intelligence Hierarchy: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/7e74c83f-05c0-4283-853a-19fbd655d2fa)

After we train the LLM on large text datasets to predict the next word, then we can **fine tune** it with labeled data.

The two most popular categories of finetuning LLMs include instruction-finetuning and finetuning for classification tasks. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/485b4e8d-a28e-4343-aea0-8db310dc34c2)

A simplified depiction of the transformer architecture: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6438893a-5642-4862-bf7d-d3e06ac9f9df)

The transformer architecture has two parts: the encoder, and the decoder.

BERT (bidirectional encoder representations from transformers) -- specialize in masked word prediction -- i.e. BERT can guess hidden/masked words in a sentence. BERT is good at text classification tasks, including sentiment prediction and document categorization.

GPT (generative pre-trained transformers) -- designed for generative tasks
How does GPT create tokens/embeddings without an encoder?

Encoder -- encoders take input text or tokens, and outputs an embedding.
what is the difference between token and embedding? <br>
![Screen Shot 2024-05-23 at 2 00 30 PM](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3f8a0576-2189-4396-9086-b68f18f4c577) <br>
tokenization converts words to numbers, whereas embedding creates sequences of tokens: <br>
![Screen Shot 2024-05-23 at 2 03 40 PM](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1fbdda42-8630-4996-a34d-ca90d88e6e28)

Decoder -- designed to generate new texts. Translates text from tokens to text?



## Chapter 1 Questions:
1. BERT specializes in masked word prediction. Bert uses an encoder.

whereas GPT  is designed for generative tasks. GPT uses a decoder.

2. E images of handwritten digits and a label of 0 through 9 in MNIST classification task
the top post could be ranked highest, and other comments are based on their upvotes. This could work for Reddit too, but I'd have less trust that the answer is actually an swer, and if it is accurate. Quora is just like stack overflow, I believe. Posts on Twitter. You could use responses to posts as labels, so there would be multiple. I'm not sure if there is a way on Twitter to see which off-shoot post got the most upvotes?


3. C. machine translation from one human language to another

4. 3 or more

5. yes, I believe so because it has two middle layers and an output layer

6. 
A. pre training is usually much more expensive and time-consuming than fine-tuning. <br>
false because fine tuning doesn't have a set amount of time. There are many reasons to fine tune an LLM, so it depends on how complex you want it.

B. pre-training is usually done with meticulouslly labeled data while finetuning is usually done on large amounts of unlabeled or self-labeling data.
true. For our MNIST classifier, all of the examples in the pretraining have a label that identify the expected output.

C. yes. Models can be fine-tuned after pre-training, for many different purposes.

D. true

E. true

F. true


7. A.

8. Prediction seems to encompass all of them because it effectively answered my question by filling in the blanks. <br>
https://chatgpt.com/c/dfa757ac-7332-4b2f-a512-422c30c82588

9. We use all 3 in the MNIST classifier. The encoder 

10. we've seen zero-shot learning in our LLMs because they have generalized functionality without specific example
C.

11. zero shot learning is being able to perform a task without any examples, whereas few-shot learning there are a few examples about how to perform that task.

12. 
GPT-3 ~175 Billion
GPT-3.5 ~175 Billion
GPT-4 ~100 Trillion

## Chapter 2 notes:
this chapter is about preparing text for tokenization, which can then be **encoded** into vector representations for the LLM. This process of converting data into a vector format is often referred to as embedding. <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d064a043-94de-4eb1-ac39-0fa073e51fb3) <br>

-how do we use these representations to train the LLM?

### Tokenizing Text
This is the process of splitting input text up into words and special characters into tokens to prepare for embedding

1. text is categorical, i.e. incompatible with mathematical operations used to implement and train neural networks

2. an embedding is a vector that represents a token? It has multiple dimensions, and is used as input to LLM for training --similar to how the pixels in the MNIST classifier were input as an array, and each pixel is a node

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6726209d-34e2-4b1c-9587-bf2a07ffa22b) <br>
for context, the vocabulary is 6 in this example, and the dimension of the embedding is 3

So that means each token in the vocabulary is represented by a row, <br>
and there is a column for each embedding dimension. <br>

I.e. each token is represented by a vector, and and each dimension is input and has an associated weight.

Each word has an input vector (token embedding) and a weight

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/9838570a-575d-413a-9628-9e5d86c5a717)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d6d0e675-ab81-435c-a493-c1b09eb6512a)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/2a5d089e-7fa2-454a-b196-30d46ac1a5de)<br>
-in other words, the embedding layer is indexed by token ID

We need to give provide the LLM aditional position information. There are two broad categories of position-aware embeddings: <br>
* Absolute positional embeddings<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/7e1dd849-6541-4be6-b7b8-07dfd5dd35e8) <br>

 
* Relative positional embeddings -- with relative positional embedding the models learns the relationships in terms of "how far apart" instead of "at which exact position." <br>
the advantage of relative positioning is that it can generalize better to sequences of varying length, even if it hasn't seen those lengths during training.

3. 256 dimensions

4.
C.
B.
D.
A.

### Human Writing
What is creativity? <br>
* Is content produced through generative AI creative? <br>
Of course. There is an art to using AI to generate stuff. It's like any other tool. You still need to come up with ideas about what to create. As technology becomes more complex, humans need ways to simplify it for the next generation. When I was in elementary school my teachers would tell me that using a calculator is cheating because people don't use calculators in the real world.. well, that was a lie. I can see value in learning how to do arithmetic so you can understand how to use the calculator, but if you are otherwise avoiding a calculator, then it is probably because you are too stubborn at this point, not for a valid reason. 

Also a major argument against generative AI is that they comb through art that other humans have created. I can understand people being frustrated by this, but it's not like this hasn't been done for all of human history already. People steal other people's art. Humans are individual, but ultimately we are a collaborative species, and the world we live in is a collaboration. I feel like humans may never live in space, maybe we just send artificial bodies with artificial intelligence, trained on the human dataset.

Creativity is maybe my favorite thing in life. Humans express themselves in creative ways, unique to themselves and their situation. Through art we can share experience. We can make abstract ideas reality. Even if you believe there is nothing more to life than survival, creativity is key to survival.
