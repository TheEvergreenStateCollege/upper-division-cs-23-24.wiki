# AI Self-Hosting
Week 08

## Ways to Think About Progress in AI

AI / ML "Tasks"
  * computer vision (image -> text)
  * speech synthesis (text -> sound)
  * chat (text -> text)
  * image generation (text -> image)

Typically, single modality input, single modality output.

GPT-4o ("omni", or multi-modal) released in past week
  * New modalities for input (encoding video, audio, etc. as (tensors of) numerical data
  * New modalities for output (decoding (tensors of) numerical data to video, audio, text)
  * Inference time (delay from when you submit your query to getting a response)
  * Fewer shots / examples needed
  * Larger models, more parameters (including weights and biases)

* (image, text) -> text
  * "This is a picture I took of a flower while hiking on Mt. Rainier, can you tell me what it is?"
* (image, text) -> (image, text)
  * "This is a photo of a house with a collapsed roof, can you generate an image of what the house will look like with a new roof?"

* Stable diffusion images 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/3839d1df-336d-406f-86e7-32c7fe35a54d)

In some tasks, we reduce one problem to another:

for speech synthesis, takes text to an image of sound frequencies, then transforms that into sound.

[Mel Sonograms]()


<img width="684" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1778a7f5-d160-4d64-b026-9a757bef7836">


## Attention Mechanism

## Connecting Different Modalities

$$ Modality = { Audio, Video, Text } $$

Something as simple as our MNIST examples already link together two modalities.

* Images -> Text (single numeric digit)

What is one way of thinking about how this connection occurs?

[From 3blue1brown's Chapter 5: What is a GPT?](https://www.youtube.com/watch?v=wjZofJX0v4M)

<img width="1427" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/48307f41-d980-4b52-a59d-6f76bc6debc5">

<img width="1401" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/9eec08ec-8e28-4827-b94c-2ccd9ae81daf">

<img width="1429" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/692afc9e-221a-46d3-a921-49310302687a">

<img width="1265" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/409136d9-af45-48a7-b91a-b13ec0bd8e80">

### Vectors, Vector Spaces, Word Embeddings, Similarity / Difference and Dimensions



### Dot Products (Vector Overlap, or Similarity)

Overlap, or cosine similarity, is the amount the two vectors 
coincide when one is projected onto the other.

This is equivalent to drawing a line from the tip of one vector until it intersects
the other at a 90 degree (perpendicular) angle.

For two normalized vectors (of length 1), this is the same as the cosine of the angle between them.

<img width="1280" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/6a6b9e4f-b716-4482-ae70-e50ab05a9c38">

[Cosine similarity images from Towards Data Science](https://towardsdatascience.com/cosine-similarity-how-does-it-measure-the-similarity-maths-behind-and-usage-in-python-50ad30aad7db)

<img width="922" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/84d04a04-eded-4a6a-a431-beb4dde50709">

Dissimilar vectors have a negative dot product.

<img width="920" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e7ff9425-3cdd-403a-8939-e53d7bed8c63">

Orthogonal vectors have zero overlap.

<img width="923" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/cec46fd3-1302-476d-bee1-da80408796df">


* What is a normalized vector's dot product with itself?

## Attention Mechanism

[From 3blue1brown's Chapter 6: Attention mechanism, visually explained](https://www.youtube.com/watch?v=eMlx5fFNoYc)

### Query Matrix 

<img width="1417" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/d8781702-c9ba-4d10-821c-cdb7325c7235">

While the embedding matrix "uplifts" words (token IDs) in a vocabulary to a (usually) larger-dimensional embedding space,
where there are many different ways for words to relate to one another (similar / different), to capture expressiveness.

the query and key matrix "projects" down to a (usually) lower-dimensional embedding space,
where it is more efficient to measure overlaps (dot products) between applying the query matrix and
getting back resulting key matrix responses, per word.


### Key Matrix 

<img width="1416" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/08c3fa25-5cbe-41d6-b0ea-fdebbfc126e0">

Questions:

* How many query / key matrices are there? How do we choose the number, and how do we train them differently?
  * Is the number of query / key matrices another dimension or hyperparameter or training?
  * Is the number of query / key matrices one-to-one?
  * How is this number related to single- vs. multi-headed attention mechanisms?

<img width="1430" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/a698f9df-4d49-4b18-8978-e287bb7fdf51">


### Masking Attention

We want to disallow later words to influence or "attend to" earlier words in a context length (chunk),
so in our overlapped query/key matrix, we zero out the lower-triangle which represent these
unwanted influences.

<img width="1299" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/bfc3c219-ebc4-4afe-8f10-472431a71ebd">

This is similar to if you are using an AI to predict the next value in time-series data,
like housing prices, animal populations, etc. You only want to train on past data, because when you run
inference, you don't have access to the future.

<img width="1053" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/fedd8813-79d7-449f-809a-7cb0cf2fe9b6">

### Value Matrix / Vector

The (masked) product of the query and key matrices in the previous step
tell you how *much* influence earlier words in a context length (chunk) have on later words.

Multiply a word's embedding by a value matrix gives a *value vector*

<img width="1408" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/2a35bc14-533b-482a-b791-a0a384d55ee1">


Interpretation: if the (previous) word is relevant (attends to) a later word, the value vector gives
the shift to add to the later word in order to better reflect the two words together (in order).

Questions: (similar to the ones for key-query matrices above)
* How many value matrices are there?
  * Are they one-to-one for each key-query matrix, or is there just one for all words? (seems unlikely)

Multiply single (masked) value matrix by block of column word vectors to get the updates $$\Delta \hat{E}$$
that we add to our embeddings $$\hat{E}$$.

### One Head of Attention



Each head of attention is parameterized by these three matrices: key, query, value, which update all the
word embeddings in a context length (chunk) at once.

<img width="1195" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/4ca4306b-e317-4fd3-b4f4-b6b7ae13032d">

<img width="855" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/6008c9fb-735f-43c6-8447-870339402eab">

Parameters / Matrix Shape Check

<img width="843" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/c06e7152-9282-4013-887c-cb260dae23bb">

<img width="1277" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/5510452a-127c-4307-a72a-653e34639afa">

<img width="899" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/cc6f457e-c983-473f-a25b-dded789216f8">

<img width="904" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/36cc265c-88a8-46b8-a0d4-0e40656fa7c1">

Our single head of attention so far was based on 
adjectives updating nouns

<img width="850" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/5ff148be-f253-4ebe-a735-5f93d71fa913">

<img width="834" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/db022062-0e66-4f7c-8eb2-545f7bbfc2ac">

<img width="854" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/216a59bd-198a-465d-96da-3495ffafc4e3">

<img width="832" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/4e224853-c778-4238-a869-793623c9acfa">
