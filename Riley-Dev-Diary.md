# SOS Winter
### Front-End
<details>
<summary>3/12/24 Tuesday</summary>
I followed along with the instructions to create a "profile.html". I am having issues on conceptualizing how to implement this in React instead of HTML, and also how to implement it into my specific project.<br />
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/02301dab-df4c-4f93-91e3-b6f0ec7e36f5")>
<br />

Response from ppham

Thanks for documenting Riley. One way to use React's ability to combine JSX (a functional, Javascript-like subset) with
collections of data is to iterate over a collection such as this code which creates an HTML image for each item in a list.

https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/assignments/ddnsc/frontend/week03/AdoptMe/src/Carousel.jsx#L28
</details>

<details>
<summary>HW 2</summary>
So it is spring and I am just now coming back to do this dev diary (sorry). I ended up completing all of the components of the Adopt Me React project last quarter, so I was struggling trying to figure out how I was going to show that I had done the work. Then I remembered that GitHub has this amazing feature called commit history, so I found the work I had committed for HW 2 and opened it in codespaces, problem solved. So I was able to get everything running on the website besides getting the individual pet pages to work once they are clicked. I tried many things to get this to work: changing the API calls from HTTP to HTTPS worked in some cases but in this case I would just indefinitely load until an error was thrown. Months later and I finally found the answer, I had the link in the API call wrong, I fixed it and everything started working! I am still getting an error regarding Details with the pets constant, since it is a reference to a reference to a reference. It doesn't seem to be causing issues with the pet page being loaded, so I will leave it.
</br />

```
const pet = results.data.pets[0];
```

```
const fetchPet = async ({queryKey}) => {
    const id = queryKey[1];

    const apiRes = await fetch(`https://pets-v2.dev-apis.com/pets?id=${id}`);

    if (!apiRes.ok) {
        throw new Error(`details/${id} fetch no work :(`);
    }

    return apiRes.json();
};

export default fetchPet;
```

```
import { useParams } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import fetchPet from "./fetchPet";
import Carousel from "./Carousel";

const Details = () => {
  const { id } = useParams();
  const results = useQuery(["details", id], fetchPet);

  if (results.isLoading) {
    return (
      <div className="loading-pane">
        <h2 className="loader">🌀</h2>
      </div>
    );
  }

  const pet = results.data.pets[0];

  return (
    <div className="details">
      <Carousel images={pet.images} />
      <div>
        <h1>{pet.name}</h1>
        <h2>{`${pet.animal} — ${pet.breed} — ${pet.city}, ${pet.state}`}</h2>
        <button>Adopt {pet.name}</button>
        <p>{pet.description}</p>
      </div>
    </div>
  );
};

export default Details;
```

```
import { useQuery } from '@tanstack/react-query';
import fetchBreedList from './fetchBreedList';

export default function useBreedList(animal) {
    const results = useQuery(["breeds", animal], fetchBreedList);
    return [results?.data?.breeds?? [], results.status];
}
```

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/63cfd4fe-07a6-41f5-a0f2-0f121082f8a2)

</details>

<details>
<summary>HW 3</summary>
So it turns out that a codespace repo gets automatically deleted after a certain length of inactivity, so the repo I did this assignment with is gone (karma for procrastination). I believe I completed up to the end of the Complete Intro to React, and will now carry on with the first three sections of Intermediate React, despite me knowing what Tailwind CSS is and having already implemented it into my final project. I actually really enjoy using Tailwind because it feels more implemented into React, like CSS is just a part of React. Also, I feel like you can write style in almost shorthand, a lot of abbreviations are used which makes it quicker. But also, it may not be as intuitive as fully writing it like in a CSS file.
```
import { Link } from "react-router-dom";
const Pet = (props) => {
  const { name, animal, breed, images, location, id } = props;
  let hero = "http://pets-images.dev-apis.com/pets/none.jpg";
  if (images.length) {
    hero = images[0];
  }
  return (
    <Link to={`/details/${id}`} className="relative block">
      <div className="image-container">
        <img src={hero} alt={name} />
      </div>
      <div className="absolute bottom-0 left-0 bg-gradient-to-tr from-white to-transparent pr-2 pt-2">
        <h1>{name}</h1>
        <h2>{`${animal} — ${breed} — ${location}`}</h2>
      </div>
    </Link>
  );
};
export default Pet;
```

```
import { useState, useContext } from "react";
import { useQuery } from "@tanstack/react-query";
import AdoptedPetContext from "./AdoptedPetContext";
import Results from "./Results";
import useBreedList from "./useBreedList";
import fetchSearch from "./fetchSearch";
const ANIMALS = ["bird", "cat", "dog", "rabbit", "reptile"];
const SearchParams = () => {
  const [requestParams, setRequestParams] = useState({
    location: "",
    animal: "",
    breed: "",
  });
  const [animal, setAnimal] = useState("");
  const [breeds] = useBreedList(animal);
  const [adoptedPet] = useContext(AdoptedPetContext);
  const results = useQuery(["search", requestParams], fetchSearch);
  const pets = results?.data?.pets ?? [];
  return (
    <div className="my-0 mx-auto w-11/12">
       <form className="p-10 mb-10 rounded-lg bg-gray-200 shadow-lg flex flex-col justify-center items-center"
        onSubmit={(e) => {
          e.preventDefault();
          const formData = new FormData(e.target);
          const obj = {
            animal: formData.get("animal") ?? "",
            breed: formData.get("breed") ?? "",
            location: formData.get("location") ?? "",
          };
          setRequestParams(obj);
        }}
      >
      {
        adoptedPet ? (
          <div className="pet image-container">
            <img src={adoptedPet.images[0]} alt={adoptedPet.name} />
          </div>
        ) : null
      }
        <label htmlFor="location">
          Location
          <input className="search-input"type="text" id="location" name="location" placeholder="Location" />
        </label>

        <label htmlFor="animal">
          Animal
          <select
            className="search-input"
            id="animal"
            name="animal"
            onChange={(e) => {
              setAnimal(e.target.value);
            }}
            onBlur={(e) => {
              setAnimal(e.target.value);
            }}
          >
            <option />
            {ANIMALS.map((animal) => (
              <option key={animal} value={animal}>
                {animal}
              </option>
            ))}
          </select>
        </label>
        <label htmlFor="breed">
          Breed
          <select disabled={!breeds.length} id="breed" name="breed" className="search-input greyed-out-disabled">
            <option />
            {breeds.map((breed) => (
              <option key={breed} value={breed}>
                {breed}
              </option>
            ))}
          </select>
        </label>
        <button className="rounded px-6 py-2 color text-white hover:opacity-50 border-none bg-orange-500">Submit</button>
      </form>
      <Results pets={pets} />
    </div>
  );
};
export default SearchParams;
```

```
import Pet from "./Pet";
const Results = ({ pets }) => {
  return (
    <div className="grid gap-4 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3">
      {!pets.length ? (
        <h1>No Pets Found</h1>
      ) : (
        pets.map((pet) => {
          return (
            <Pet
              animal={pet.animal}
              key={pet.id}
              name={pet.name}
              breed={pet.breed}
              images={pet.images}
              location={`${pet.city}, ${pet.state}`}
              id={pet.id}
            />
          );
        })
      )}
    </div>
  );
};
export default Results;
```
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/0c04434b-4040-4aa0-bb18-d87bfc6d5492)

</details>

<details>
<summary>HW 6</summary>
Description </br />
Image
</br />
</details>

<details>
<summary>HW 8</summary>
Description </br />
Image
</br />
</details>

### Infrastructure
<details>
<summary>HW 3</summary>
Description </br />
Image
</br />
</details>

<details>
<summary>HW 6</summary>
Description </br />
Image
</br />
</details>

<details>
<summary>HW 8</summary>
Description </br />
Image
</br />
</details>

# SOS Spring
### AI Self Hosting
<details>
<summary>4/25/24 Thursday</summary>
So I followed most of the instructions with some shortcuts that I found were easier. I recorded 5 minutes of a food review from Reviewbrah (Report of the Week). I installed TTS while I was recording the 5 minutes of the video. I just used a free converter online to convert the .webm to a .ogg. I then just dragged the .ogg into my codespace and ran it through sox to get rid of the silent portions. I ran the TTS with the converted .wav and was able to get decently convincing voice synthesis. I used his intro in the first test, and one of his iconic sayings "My disappointment is immeasurable... and my day is ruined". I didn't realize how much he emphasizes certain words in his intro, which I attempted to recreate with the text, but didn't end up nailing it. Also, he was outside for the review, which added a lot of background noise to the recording. Next time I will use a review that is filmed inside to minimize that. </br />
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/1f4fa7b2-8be4-4fff-aec9-48c6a1606c7b")>
</br />
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/23ee53ec-3893-4df2-a482-cbaf90d51cc4")>
</br />

Questions:

**Has listening to your chosen voice produced an emotional reaction for you? Say as much as you're comfortable.**\
    Not really, I imagine it would be more emotional had I done my own voice/someone I know.\
**Has it changed your ethical considerations that you wrote about at the beginning of the lab?**\
    I already had reservations about how ethical voice synthesis was, and this kind of reinforced my feeling that it can be really dangerous depending on who's voice you are synthesizing.\
**What would you better like to understand about the voice cloning process?**\
How deep the neural network goes, how the audio files compare to the handwriting png's
</details>
<details>
<summary>5/5/24 Thursday</summary>

```
Output 1: Counting total words and printing the first hundred words
Total number of character: 120284
The Project Gutenberg eBook of Betty Crocker picture cooky book
    
This ebook is for the use of 

Output 2: Splitting on whitespace and punctuation marks
['\ufeffThe', 'Project', 'Gutenberg', 'eBook', 'of', 'Betty', 'Crocker', 'picture', 'cooky', 'book', 'This', 'ebook', 'is', 'for', 'the', 'use', 'of', 'anyone', 'anywhere', 'in', 'the', 'United', 'States', 'and', 'most', 'other', 'parts', 'of', 'the', 'world']

Output 3: Assigning vocabulary words to token IDs
('!', 0)
('"', 1)
('#72443]', 2)
('$1', 3)
('$5', 4)
('(', 5)
(')', 6)
('***', 7)
('*2', 8)
('*4', 9)
('*In', 10)
('*Or', 11)
('*⅓', 12)
(',', 13)
('-', 14)
('--', 15)
('.', 16)
('000', 17)
('1', 18)
('1-cup', 19)
('10', 20)
('11', 21)
('12', 22)
('128', 23)
('12″', 24)
('13', 25)
('14', 26)
('14-15', 27)
('15', 28)
('15-oz', 29)
('1500', 30)
('16', 31)
('16-21', 32)
('17', 33)
('175', 34)
('18', 35)
('19', 36)
('1939', 37)
('1948', 38)
('1¼', 39)
('1¼″', 40)
('1½', 41)
('1½″', 42)
('1¾', 43)
('1″', 44)
('1⅓', 45)
('1⅔', 46)
('1⅛', 47)
('1⅜', 48)
('2', 49)
('20', 50)

Output 4: Encoding a sentence from the dataset
[3375, 1025, 654, 1854, 2462, 301, 437, 2583, 1662, ... 16]

Output 5: Round-trip decoding back to a sentence from token IDs
"The Project Gutenberg eBook of Betty Crocker picture cooky book ..."

Output 6: Encoding a new test sentence not from the dataset
Traceback (most recent call last):
File "/workspaces/upper-division-cs/ai-24sp/assignments/rilesbe/week5/tokenizer.py", line 135, in <module>
     tokenizer.encode(text)
   File "/workspaces/upper-division-cs/ai-24sp/assignments/rilesbe/week5/tokenizer.py", line 14, in encode
    ids = [self.str_to_int[s] for s in preprocessed]
 File "/workspaces/upper-division-cs/ai-24sp/assignments/rilesbe/week5/tokenizer.py", line 14, in <listcomp>
  ids = [self.str_to_int[s] for s in preprocessed]
 KeyError: 'Hello'

Output 7: Adding meta-tokens to end of vocabulary
('\ufeffThe', 3375)
('<|endoftext|>', 3376)
('<|unk|>', 3377)

Output 8: Encoding a sentence using both known and unknown tokens
"The Project Gutenberg eBook of Betty Crocker picture cooky book ..."
```
</details>

<details>
<summary>AI Morning Exercises 07</summary>
Question 0. Which of the following vectors is a one-hot encoding? </br />
The vector to the right is a one-hot encoding.
How would you describe a one-hot encoding in English?
Converting categorical information into a format that can be used in a learning algorithm.
Question 1. What is an (x,y) training example (in English)?
Hint: In MNIST, x is a 784-pixel image, and y is a single character label from 0 to 9.  </br />
An (x,y) training example is represented as a tuple where x is the data as a whole, and y is a single label in that set.

Question 2. We call large texts for training a GPT "self-labeling" because we can sample from the
text in a sliding window (or batches of words).

Match the following terms (A,B,C) with its definition below (1,2,3):

A. max_length in = ii. chunk size, or number of token IDs to group together into one x or y of a training example (x,y) /n

B. stride = i. the number of token IDs to "slide" forward from one (x,y) training example to the next (x,y) training example /n

C. batch size = iii. the number of (x,y) training examples returned in each call to next of our dataloader's iterator. /n

Question 3. Because embedding is stored as a matrix, and we studied how neural network weights can also be stored
in a matrix, we can view the operation of transforming an input vector into an embedding as a two-layer neural network.

For example, this neural network has layers of [4,3] meaning 4 nodes in the first layer and 3 nodes in the 2nd layer.

We ignore biases for now, or assume they are biases of all zeros.

The weights for the above neural network are a matrix that takes column vectors of size 4 to column vectors of size 3. Using the rules of matrix multiplication, what is the size of this weights matrix?  /n


Question 4. In the above problem, we can treat the input to this [4,3] neural network as a single
token ID (as a one-hot encoding) that we wish to convert to its embedding (in a higher-dimensional feature space).

Question 5. Suppose your embedding matrix (created in Section 2.7 of the book) looks like the example below:
image
If you select and print out the embedding for a particular token ID, you get

tensor([[ 1.8960, -0.1750,  1.3689, -1.6033]], grad_fn=<EmbeddingBackward0>)
(Ignored the requires_grad and grad_fn parameters for now).

A) Which token ID did you get an embedding for? (Remember it is 0-based indexing) B) Which of the following is true? i) Your vocabulary has 4 token IDs in it, and the embedding output dimension is 7 ii) Your vocabulary has 7 token IDs in it, and the embedding output dimension is 4 iii) Both iv) Neither
</details>

### Software Construction
<details>
<summary>HW 1</summary>
Description </br />
Image
</br />
</details>
