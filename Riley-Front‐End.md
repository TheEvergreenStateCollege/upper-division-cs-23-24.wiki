[Back](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Riley-Dev-Diary) <br />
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
