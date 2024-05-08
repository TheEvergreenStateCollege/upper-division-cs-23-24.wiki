# AI Homework 06

[Back to AI Self-Hosting]()

## AI Reading

Read the second half of Chapter 2 in the [Raschka LLM book]().
### Questions

1. Match each of the red or the blue diagram below with one
of the following processes:

* Encoding text from words to token IDs (integers).
* Decoding from token IDs (integers) to words.

<img width="500" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/df9a3bb3-cf44-41d8-84b4-cce55554d474">

<img width="497" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/7b116282-c1ad-475e-b554-8d260207bd85">

2. What are the two special tokens added to the end of the vocabulary shown in the tokenizer below? What are their token IDs?

<img width="499" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/8103b081-484b-4a0a-8b20-f1a0b772b3cf">

3. The following diagram shows multiple documents being
combined (concatenated) into a single large document to
provide a high-quality training dataset for a GPT.

What is the special token that separates the original
documents in the final combined dataset? How can you tell
how many original documents were combined into this dataset?

<img width="500" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/8bb174be-220f-4b86-89ac-d2edc3548e81">

4. Using the byte-pair-encoding tokenizer, unknown words
are broken down into single and double-letter pairs.

<img width="594" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/0ebf9b2a-45f7-42d1-b318-f1d01315c80e">

What are some of the advantages of this approach?
Let's use the example of a long, but unusual word,
"Pneumonoultramicroscopicsilicovolcanoconiosis" which
might be broken down into smaller word parts 
like "Pn-eu-mono-ul-tra-micro-scopic-silico-volcano-conio-sis". 

For each choice
below, explain why it is an advantage of disadvantage of this
approach.

* It lets the GPT learn connections between the long word and shorter
words based on common parts, like "pneumonia", "microscope", or "volcano".
* This approach can work in any language, not just English.
* All words are broken down in the same way, so the process is deterministic and results from repeated runs will be similar.
* The system will handle any word it encounters in chat or inference, even if it has never seen the word during training.
* It is easier than looking up the word in a hashtable, not finding it, and using a single `<|unk|>` unknown special token.
