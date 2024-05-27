### AI Homework Week 5
_Link to [original assignment](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Homework%E2%80%9005)_
***
### Chapter 1 Questions

<details>
    <summary>1. What is the difference between a GPT and an LLM? Are the terms synonymous?</summary>

LLMs don't necessarily use transformers. GPT's are models built on the transformer architecture, and they're built for text generation (like suggestive text), whereas LLMs have a wider range of capacity. 
</details>

<details>
   <summary> 2a. Labeled training pairs of questions and answers, in the model of "InstructGPT" are most similar to which of the following?
</summary>

* A. <b>Posts from Stackoverflow which have responses to them. </b>
* B. Posts on Twitter/X and their replies 
* C. Posts on Reddit and their replies 
* D. <b>Posts on Quora and their replies </b>
* E. Images of handwritten digits and a label of 0 through 9 in the MNIST classification task
</details>

<details>
   <summary> 2b. For each one, are there multiple labels for a training datapoint, and if so, is there a way to rank the quality or verity (closeness to the truth) of the labels with respect to their training datapoint?</summary>

* A. Posts from Stackoverflow which have responses to them. <b>Each response is a label, whose verity can be determined my a metric like upvoting.</b>
* B. Posts on Twitter/X and their replies <b>Each reply is a label, whose verity can be asserted by a tweets popularity.</b>
* C. Posts on Reddit and their replies <b>Similarly to Stack Overflow, each response is a label, whose verity can be determined my a metric like upvoting.</b>
* D. Posts on Quora and their replies <b>Similarly to Reddit and Stack Overflow response is a label, whose verity can be determined my a metric like upvoting.</b>
* E. Images of handwritten digits and a label of 0 through 9 in the MNIST classification task <b>The MNIST dataset is pre-labeled, so we can assume it's verified.</b>
</details>
<details>
<summary>
3. The GPT architecture in the paper "Attention is All You Need" was originally designed for which task? </summary>

* A. Passing the Turing test 
* B. Making up song lyrics 
* C. <b>Machine translation from one human language to another</b>
* D. Writing a novel

</details>

<details>
<summary>
    4. How many layers of neural networks is considered "deep learning" in the Rashka text?</summary>
Rashka defines a deep learning neural net as a network composed 3 or more layers.
</details>
<details>
<summary>   
 5. Is our MNIST classifier a deep learning neural network by this definition?</summary>
Yes; our MNIST classifier had 3 layers - although 3Blue1Brown's model had 4. 
</details>
<details>
<summary>    
6. For each statement about how pre-training is related to fine-tuning for GPTs:<ul>
    <li>If the statement is true, write "True" and give an example. 
    <li>If the statement is false, write "False" and give a counter-example. </ul></summary>


* A. Pre-training is usually much more expensive and time-consuming than fine-tuning. 
<b>True - ChatGPT cost approximately $4.8 million dollars to pretrain, but anyone with API access is allowed to fine-tune it for comparatively minimal cost.</b>
* B. Pre-training is usually done with meticulously labeled data while finetuning is usually done on large amounts of unlabeled or self-labeling data. LLMs are finetuned a labeled target datasets. 
<b>False - GPT models use next-word prediction, a form a self-labeling.</b>
* C. A model can be fine-tuned by different people than the ones who originally pre-trained a model. 
<b>True - once a model has been pre-trained, it is ready for finetuning. The embedding vector to finetune a model can be produced by someone else to achieve their more task-specific need.</b>
* D. Pre-training is to produce a more general-purpose model, and fine-tuning specializes it for certain tasks. 
<b>True - ChatGPT is more general purpose, but other models might be fine-tuned for code generation, or for understanding a PDF or company's financial data.</b>
* E. Fine-tuning usually uses less data than pre-training. 
<b>True - finetuning requires labelled database and is intended to produce a model more suitable for specific work.</b>
* F. Pre-training can produce a model from scratch, but fine-tuning can only change an existing model.
<b>True - these are the two main steps of training LLMs: pre-training, and finetuning.</b>
</details>
<details>
<summary> 
    7. GPTs work by predicting the next word in a sequence, given which of the following as inputs or context? </summary>

* <b>Input</b>A. The existing words in sentences it has already produced in the past.
* <b>Context</b>B. Prompts from the user 
* <b>Context</b>C. A system prompt that frames the conversation or instructs the GPT to behave in a certain role or manner 
* <b>Context</b>D. New labeled pairs that represent up-to-date information that was not present at the time of training 
* <b>Context</b>E. The trained model while includes the encoder, decoder, and the attention mechanism weights and biases

</details>
<details>
<summary>    
 8. The reading distinguishes between these three kinds of tasks that you might ask an AI to do: 
    <ul><li>Predicting the next word in a sequence (for a natural language conversation) 
    <li>classifying items, such as a piece of mail as spam, or a passage of text as an example of Romantic vs. realist literature 
    <li>Answering questions on a subject after being trained with question-answer examples </ul> Open your favorite AI chat (these are probably all GPTs currently) such as OpenAI ChatGPT, Google's Gemini, Anthropic's Claude, etc.
Have a conversation where you try to understand how these three tasks are the same or different. In particular, is one of these tasks general-purpose enough to implement the other two tasks?
Copy and paste a link to your chat into your dev diary entry.</summary><br>
<b>If few-shot prompting had been more successful - I might have imagined it could substitute for the other two tasks.  </b>

<b>Note - I was not able to save links to my confirmation (perhaps because my plebian-level access to Claude. Screenshots included below instead.</b>
<table>
<tr>
<th>Task</th>
<th>Outcome</th>
<th>Grade</th>
</tr>
<tr>
<td>Prediction</td>
<td><img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/ae1130d0-df16-41f8-852e-2478e7015ace" width=600/></td>
<td> :green_circle: </td> 
</tr>

<tr>
<td>Few-Shot Prompting</td>
<td><img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/67229dc4-f846-4819-ad7d-7f4a77b5f2ff" width=600/></td>
<td> :red_circle: </td> 
</tr>

<tr>
<td>Classification</td>
<td><img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/edf868f4-8785-4997-8a13-3d2cc6fdddf9" width=600/></td>
<td> :red_circle: </td> 
</tr>

</table>
</details>

<details>
<summary>    
 9. Which of the following components of the GPT architecture might be neural networks, similar to the MNIST classifier we have been studying? Explain your answer. </summary>
Answer selected in <b>bold</b>
<br>
<ul>
<li>A. Encoder, that translates words into a higher-dimensional vector space of features 
<li>B. <b>Tokenizer, that breaks up the incoming text into different textual parts</b> 
<li>C. Decoder, the translates from a higher-dimensional vector space of features back to words
</ul>

<b>The encoder and decoder seem to work more similarly to a dictionary (with the added complexity of moving between dimensions). The tokenizer must determine which features of the words are the most important for next-word prediction, a task well suited for neural networks.</b>

</details>
<details>
<summary>     
10. What is an example of zero-shot learning that we have encountered in this class already? Choose all that apply and explain. </summary>
<br>
<ul>
<li>A. Using an MNIST classifier trained on numeric digits to classify alphabetic letters instead.</li> 
<li>B. Using the YourTTS model for text-to-speech to clone a voice the model has never heard before</li> 
<li><b>C. Using ChatGPT or a similar AI chat to answer a question it has never seen before with no examples</b></li>
<li>D. Using spam filters in Outlook by marking a message as spam to improve Microsoft's model of your email reading habits</li>
<br>
<b>Reasoning: C is the only example of zero-shot learning - because a prompt is being posed without explanation provided. Example A include a labelled dataset as context, B is an instance of fine tuning, and D is an example that is likely using an algorithm with previous data (other mail) to classify what is and isn't spam.</b>
</ul>
</details>
<details>
<summary>     
11. What is zero-shot learning, and how does it differ from few-shot or many-shot learning?</summary>
<br><b>Zero-shot learning is the practice of giving a LLM a prompt without prior established context. In contrast, few-shot or many-shot learning tasks provide examples, within their prompt.</b>
</details>
<details>
<summary>     
12. What is the number of model parameters quoted for GPT-3, a predecessor of the model used to power the first ChatGPT product?</summary>
<br><b>Answer: 175 Billion Parameters</b>
</details>

### Chapter 2 Questions (Part 1)

<details>
<summary>     
1. Why can't LLMs operate on words directly? (Hint: think of how the MNIST neural network works, with nodes that have weighted inputs, that are converted with a sigmoid, and fire to the next layer. These are represented as matrices of numbers, which we practiced multiplying with Numpy arrays. The text-to-speech system TTS similarly does not operate directly on sound data.)</summary><br>
LLMs needs to operate mathematically on its input to predict an output, so all words needs to be tokenized to prepare them as input. 
</details>


<details>
<summary>     
2. What is an embedding? What does the dimension of an embedding mean?</summary><br>
<b>An embedding is a vector representation of a token - the dimension of the embedding represents the length of this vector.</b>
</details>
<details>
<summary>     
3. What is the dimension of the embedding used in our example of Edith Wharton's short story "The Verdict"? What is it for GPT-3?</summary><br>
<table>

<tr>
<td></td>
<td>dimension</td>
</tr>
<tr>
<td>"The Verdict"</td>
<td>256</td>
</tr>
<tr>

<td>GPT-3</td>
<td>12,228</td>
</tr>
</table>
</details>
<details>
<summary>     
4. Put the following steps in order for processing and preparing our dataset for LLM training</summary><br>
<table>
<tr>
<td>1.</td>
<td>C. Breaking up natural human text into tokens, which could include punctuation, whitespace, and special "meta" tokens like "end-of-text" and "unknown" </td>
</tr>

<tr>
<td>2.</td>
<td> B. Giving unique token IDs (numbers) to each token. </td>
</tr>

<tr>
<td>3.</td>
<td> D. Converting token IDs to their embeddings, for example, using Word2Vec</td>
</tr>

<tr>
<td>4.</td>
<td>A. Adding position embeddings to the token word embeddings </td>
</tr>
</table>
</details>

### Human Writing
[Read/listen Part I of an interview of David Deutsch by Naval Ravikant and Brett Hall](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%90Reading%E2%80%90Deutsch%E2%80%90Files%E2%80%90I)
Write a response to this piece of 500 words or more. Use any of the questions below to guide your thinking or react against them.
    • Form and describe a potential philosophy of when you will source a dataset for AI training. When and in what contexts do you hope to gather data for training an AI model? 
        ◦ Are there any principles or past experiences that have led you to choose this philosophy? 
        ◦ What is David Deutsch's apparent philosophy of AI use? How have his thoughts affected your policy if at all? 
    • What is a use of AI that you are interested in, either that you've seen publicly or that you've considered as a thought experiment? 
    • What is creativity? 
        ◦ What is David Deutsch's apparent definition of creativity? Or, what does he think creativity is not? (anti-definitions) 
        ◦ Is it necessary for AIs to be creative in order to be considered intelligent, or vice versa? 
        ◦ Is creativity important? Why or why not? 
            ▪ Expand your answer above to include both your own personal preferences and circumstances, as well as within human society as a whole. 
        ◦ Are there any negative effects of creativity or creative freedom? Why or why not?
