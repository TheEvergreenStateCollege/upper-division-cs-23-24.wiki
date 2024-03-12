# Paul Pham Dev Diary

## 12 March 2024 - Tuesday

I created a static `profile.html` with a hard-coded JSON to practice rendering a logged-in user's data.
This will come from a `fetch` to a public API when it's ready.

This is data from two random U.S. cities from my database

```json
[
        {
            "id": 12357,
            "name": "Barstow",
            "createdAt": "2024-03-05T17:56:43.302Z",
            "latitude": 34.8661,
            "longitude": -117.0471,
            "population": 25235,
            "authorId": 1
        },
        {
          "id": 12358,
        "name": "Avon Lake",
        "createdAt": "2024-03-05T17:56:43.322Z",
        "latitude": 41.4944,
        "longitude": -82.0159,
        "population": 25220,
        "authorId": 1
        }
    ]
```

I added this script to render the above data, one "card" per city.

```javascript
    const bodyTag = document.getElementsByTagName("body")[0];

    for (let i in jsonData) {
        const cityCard = document.createElement("div");
        cityCard.classList = ["city-card"];

        const cityName = document.createElement("header");
        cityName.innerHTML = `<b>${jsonData[i].name}</b>`;
        
        cityCard.appendChild(cityName);

        const cityLat = document.createElement("p");
        cityLat.innerHTML = jsonData[i].latitude;

        const cityLong = document.createElement("p");
        cityLong.innerHTML = jsonData[i].longitude;

        cityCard.appendChild(cityLat);
        cityCard.appendChild(cityLong);
        
        bodyTag.appendChild(cityCard);
    }
```

The page rendering two cities currently looks like this

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/f4b81a93-e073-4a95-a70c-e3fd02300770)

My next step is to add text labels to the fields: latitude, longitude, population,
and put them on separate lines. Maybe add an image or link to a Google Maps page for that city.