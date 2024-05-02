# Mika Krause Dev Diary

## 3/12/2024 - Tuesday

created profile.html, added user created twigs and displayed on page

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="../styles.css">
    <title>profile</title>
</head>
<body>

<script type="text/javascript">

    const jsonData = [  //let user add new twigs
        {
            "authorId": 1,
            "family" : "Rosaceae" ,
            "genus" : "Pyrus" ,
            "species" : "malus" ,
            "CommonName" : "Apple" ,
            "arrangement" : "alternate" ,
            "twig" : "Twigs moderately stout, pubescent with matted hairs; dark reddish-brown beneath the overcoating of gray pubescence, somewhat angled below the leaf scars; lenticels inconspicuous, scattered; short thick spurs present on older twigs." ,
            "bud" : "Buds 3/16 to 1/4 inch long, appressed to the stem; scales several, densely gray-pubescent, reddish-brown beneath the pubescence, obtuse, often mucronate." ,
            "leafscars" : "Leaf scars alternate, raised, lunate, scalloped beneath the bundle scars: bundle scars 3, large; phyllotaxy 2/5." ,
            "image" : [ "https://api.gbif.org/v1/image/cache/fit-in/500x/occurrence/3705525959/media/1cc661f144a984834d2729136342cabe" ],
            "herbariums" : "https://burkeherbarium.org/imagecollection/taxon.php?Taxon=Malus+domestica" 
        },
        {
            "authorId": 1,
            "family" : "Rosaceae" ,
            "genus" : "Crataegus" ,
            "species" : "douglasii" ,
            "CommonName" : "Western Hawthorn" ,
            "arrangement" : "alternate" ,
            "twig" : "Twigs slender, often with short internodes, dull red or brown, lustrous to dull, with dense gray pubescence and mealy scurf; armed with stout thorns at right angles to stems; these, morphologically, modified branches with leaf scars near their bases; lenticels few, small and inconspicuous, slightly raised." ,
            "bud" : "Buds mostly under 1/8 inch long, blunt, rounded at the apex on mature plants, acute on young rapidly growing specimens; scales many, small, dry, sparingly scurfy, the lower scales sparsely pubescent, the lowest pair swollen, fleshy at the base, leaf blade rudiments imbricate." ,
            "leafscars" : "Leaf scars raised, alternate, round to half round; on young rapidly growing twigs a petiole cushion remaining, this usually absent in mature slowly growing trees; bundle scars 3, obscured by a mealy scurf; phyllotaxy 2/5." ,
            "image" : [ "https://burkeherbarium.org/imagecollection/wtu17000/tb/wtu017003.jpg" , "https://burkeherbarium.org/imagecollection/wtu17000/tb/wtu017004.jpg", "https://burkeherbarium.org/imagecollection/wtu17000/tb/wtu017006.jpg"],
            "herbariums" : "" 
        }
    ];

    //render user twigs
    const bodyTag = document.getElementsByTagName("body")[0];

    for (let i in jsonData){
        const userTwigCard = document.createElement("div");
        userTwigCard.classList = ["newTwig-card"];

        //add common name as header
        const userTwigName = document.createElement("header");
        userTwigName.innerHTML = jsonData[i].CommonName;
        userTwigCard.appendChild(userTwigName);

        //add scientif name
        const userTwigSci = document.createElement("p");
        userTwigSci.innerHTML = jsonData[i].genus + ' '+ jsonData[i].species;
        userTwigCard.appendChild(userTwigSci);

        //add to page
        bodyTag.appendChild(userTwigCard);
    }

    /*
    // If you already  able to serve API calls

    //You code will look like below
    //How will you handle errors?
    //What is the difference between error in `await fetch`
    const response = await fetch('/api/profile'
        {
            "method": "GET",
            "headers": {
                "Authorization": `Bearer ${token}`
            }
        }
    );
    const jsonData = await response.json();
    */

</script>
    
</body>
</html>
```
page looks like this

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114369920/d66a0038-8714-4e55-b427-6b11297c576c)

Next, see if my twigCard code will work with this

it does work!

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="../styles.css">
    <title>profile</title>
</head>
<body>

    <div id= cardHolder></div>

    <script src="../js/generalMake.js"></script> 
    <script src="../js/twigCards.js"></script> 
<script type="text/javascript">

    const jsonData = [  //let user add new twigs
        {
            "authorId": 1,
            "family" : "Rosaceae" ,
            "genus" : "Pyrus" ,
            "species" : "malus" ,
            "CommonName" : "Apple" ,
            "arrangement" : "alternate" ,
            "twig" : "Twigs moderately stout, pubescent with matted hairs; dark reddish-brown beneath the overcoating of gray pubescence, somewhat angled below the leaf scars; lenticels inconspicuous, scattered; short thick spurs present on older twigs." ,
            "bud" : "Buds 3/16 to 1/4 inch long, appressed to the stem; scales several, densely gray-pubescent, reddish-brown beneath the pubescence, obtuse, often mucronate." ,
            "leafscars" : "Leaf scars alternate, raised, lunate, scalloped beneath the bundle scars: bundle scars 3, large; phyllotaxy 2/5." ,
            "image" : [ "https://api.gbif.org/v1/image/cache/fit-in/500x/occurrence/3705525959/media/1cc661f144a984834d2729136342cabe" ],
            "herbariums" : "https://burkeherbarium.org/imagecollection/taxon.php?Taxon=Malus+domestica" 
        },
        {
            "authorId": 1,
            "family" : "Rosaceae" ,
            "genus" : "Crataegus" ,
            "species" : "douglasii" ,
            "CommonName" : "Western Hawthorn" ,
            "arrangement" : "alternate" ,
            "twig" : "Twigs slender, often with short internodes, dull red or brown, lustrous to dull, with dense gray pubescence and mealy scurf; armed with stout thorns at right angles to stems; these, morphologically, modified branches with leaf scars near their bases; lenticels few, small and inconspicuous, slightly raised." ,
            "bud" : "Buds mostly under 1/8 inch long, blunt, rounded at the apex on mature plants, acute on young rapidly growing specimens; scales many, small, dry, sparingly scurfy, the lower scales sparsely pubescent, the lowest pair swollen, fleshy at the base, leaf blade rudiments imbricate." ,
            "leafscars" : "Leaf scars raised, alternate, round to half round; on young rapidly growing twigs a petiole cushion remaining, this usually absent in mature slowly growing trees; bundle scars 3, obscured by a mealy scurf; phyllotaxy 2/5." ,
            "image" : [ "https://burkeherbarium.org/imagecollection/wtu17000/tb/wtu017003.jpg" , "https://burkeherbarium.org/imagecollection/wtu17000/tb/wtu017004.jpg", "https://burkeherbarium.org/imagecollection/wtu17000/tb/wtu017006.jpg"],
            "herbariums" : "" 
        }
    ];

    //render user twigs
    /*
    const bodyTag = document.getElementsByTagName("body")[0];

    for (let i in jsonData){
        const userTwigCard = document.createElement("div");
        userTwigCard.classList = ["newTwig-card"];

        //add common name as header
        const userTwigName = document.createElement("header");
        userTwigName.innerHTML = jsonData[i].CommonName;
        userTwigCard.appendChild(userTwigName);

        //add scientif name
        const userTwigSci = document.createElement("p");
        userTwigSci.innerHTML = jsonData[i].genus + ' '+ jsonData[i].species;
        userTwigCard.appendChild(userTwigSci);

        //add to page
        bodyTag.appendChild(userTwigCard);
    } */

    makeCards(jsonData);

    /*
    // If you already  able to serve API calls

    //You code will look like below
    //How will you handle errors?
    //What is the difference between error in `await fetch`
    const response = await fetch('/api/profile'
        {
            "method": "GET",
            "headers": {
                "Authorization": `Bearer ${token}`
            }
        }
    );
    const jsonData = await response.json();
    */

</script>

</body>
</html>
```

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114369920/e4d0a148-6058-42d3-800b-ec14ce3b258f)

## Web Front End - Homework 02
[upper-division-cs](https://github.com/TheEvergreenStateCollege/upper-division-cs/tree/main)/[web-24wi](https://github.com/TheEvergreenStateCollege/upper-division-cs/tree/main/web-24wi)/[assignments](https://github.com/TheEvergreenStateCollege/upper-division-cs/tree/main/web-24wi/assignments)/[MAK](https://github.com/TheEvergreenStateCollege/upper-division-cs/tree/main/web-24wi/assignments/MAK)/[frontend](https://github.com/TheEvergreenStateCollege/upper-division-cs/tree/main/web-24wi/assignments/MAK/frontend)/[week2](https://github.com/TheEvergreenStateCollege/upper-division-cs/tree/main/web-24wi/assignments/MAK/frontend/week2)/
watch from [Complete Intro to Web Development, v3](https://frontendmasters.com/courses/web-development-v3/) (book [Complete Intro to Web Dev v3](https://btholt.github.io/complete-intro-to-web-dev-v3/)) and take notes
	Section 3: Javascript
	Section 4: Putting It All Together (HTML, CSS, Javascript)

try doing this on my own
have html and css, working on script

index.html
```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class= "calculatorBox">
   
        <div id="display" class="fourRow">test</div>
       
        <button class="funButton doubleRow">c</button>
        <button class="funButton">←</button>
        <button class="funButton">÷</button>
       
        <button class="numButton">7</button>
        <button class="numButton">8</button>
        <button class="numButton">9</button>
        <button class="funButton">x</button>
   
        <button class="numButton">4</button>
        <button class="numButton">5</button>
        <button class="numButton">6</button>
        <button class="funButton">-</button>
       
        <button class="numButton">1</button>
        <button class="numButton">2</button>
        <button class="numButton">3</button>
        <button class="funButton">+</button>
       
        <button class="numButton tripleRow">0</button>
        <button class="funButton">=</button>
       
      </div>
    <script src="calculator.js"></script>
  </body>
</html>
```

styles.css
```
.calculatorBox{
    display: grid;
    grid-template-columns: 3rem 3rem 3rem 3rem;
    width: 12.5rem;
    gap: .1rem;
    background-color:black;
    font-family: monospace;
  }
 
  .calculatorBox button{
    height: 3rem;
    width: auto;
    color: white;
    text-align: center;
    font-size: 2rem;
  }
 
  .numButton{
    background-color: lightgray;
   }
  .numButton:hover {
    background-color: gray;
  }
 
  .funButton{
    background-color: orange;
  }
  .funButton:hover {
    background-color: darkorange;
  }
 
  #display{
    height: 3rem;
    background-color: black;
    color: white;
    font-size: 2rem;
  }
 
  .doubleRow{
    grid-column: 1 / 3;
  }
 
  .tripleRow{
    grid-column: 1 / 4;
  }
 
  .fourRow{
    grid-column: 1 / 5;
  }
```

get clicked button to show on display

added onclick to numButton

html
```javascript
<body>
  <div class= "calculatorBox">
    
	<div id="display" class="fourRow">0</div>
    
	<button class="funButton doubleRow">c</button>
	<button class="funButton">←</button>
	<button class="funButton">÷</button>
    
	<button class="numButton" onclick="num(7)">7</button>
	<button class="numButton" onclick="num(8)">8</button>
	<button class="numButton" onclick="num(9)">9</button>
	<button class="funButton">x</button>

	<button class="numButton" onclick="num(4)">4</button>
	<button class="numButton" onclick="num(5)">5</button>
	<button class="numButton" onclick="num(6)">6</button>
	<button class="funButton">-</button>
    
	<button class="numButton" onclick="num(1)">1</button>
	<button class="numButton" onclick="num(2)">2</button>
	<button class="numButton" onclick="num(3)">3</button>
	<button class="funButton">+</button>
    
	<button class="numButton tripleRow" onclick="num(0)">0</button>
	<button class="funButton">=</button>
    
  </div>
</body>
```
and a function to show number on display

js
```javascript
function num(a){
   document.getElementById("display").innerHTML = a;
}
```
move number to right

css
```
#display{
  height: 3rem;
  background-color: black;
  color: white;
  font-size: 2rem;
  text-align: right;
}
```
make hold number and allow multiple numbers

js
```javascript
let holdNum = 0;

function num(a){
  holdNum = (holdNum * 10) + a;
   document.getElementById("display").innerHTML = holdNum;
}
```

added clear by zeroing the holdNum

html
```javascript
	<button class="funButton doubleRow" onclick="clearNums()">c</button>
```
js
```javascript
function clearNums(){
  holdNum = 0;
  document.getElementById("display").innerHTML = holdNum;
}

```
added back space by /10 and rounding down (basically opposite of num)

html
```javascript
	<button class="funButton" onclick="back()">←</button>
```

js
```javascript
function back(){
  holdNum = Math.floor(holdNum/10);
  document.getElementById("display").innerHTML = holdNum;
}
```

got adding to work
holds 2 numbers (holdNum, storedNum)
adds them together and puts value in storedNum
sets holdNum 0 

solve checks if needs to do more math
and if so sends it back to get mathed before displaying 

html
```javascript
	<button class="funButton" onclick="MathNum('add')">+</button>
    
	<button class="numButton tripleRow" onclick="num(0)">0</button>
	<button class="funButton" onclick="solve()">=</button>
```

js
```javascript
function clearNums(){ 	//clears all numbers
  holdNum = 0;
  storedNum = 0;
  document.getElementById("display").innerHTML = holdNum;
  console.log(holdNum, storedNum); //testing
}


function MathNum(type){
  lastType = type;
 
  if(type === "add"){
	console.log(holdNum, '+', storedNum); //testing
	storedNum = holdNum + storedNum;
	holdNum = 0;
	document.getElementById("display").innerHTML = holdNum;
	console.log(holdNum, storedNum); //testing
  }
}
 
 function solve(){
   if(holdNum != 0){  
  	MathNum(lastType);
	}
	document.getElementById("display").innerHTML = storedNum;
   console.log("="); //testing
 }
```

had some trouble with subtracting
start and clears storeNum was 0 and it would just minus from that 
fixed by setting stored number to null when empty and added a check for if storeNum was empty to move holdNum to it
and equal checkers anyway for last type

html
```javascript
 <button class="funButton" onclick="MathNum('sub')">-</button>
```

js
```javascript
let storedNum = null;

function clearNums(){ 	//clears all numbers
  holdNum = 0;
  storedNum = null;
  document.getElementById("display").innerHTML = holdNum;
  console.log(holdNum, storedNum); //testing
}

function MathNum(type){
  lastType = type;
 
  if(storedNum == null){
	storedNum = holdNum;
	holdNum = 0;
  }
 
  else if(type === "add"){
	console.log(holdNum, '+', storedNum); //testing
	storedNum = storedNum + holdNum;
  }
 
  else if(type === "sub"){
	console.log(holdNum, '- ', storedNum); //testing
	storedNum = storedNum - holdNum;
  }
 
  holdNum = 0;
  document.getElementById("display").innerHTML = holdNum;
  console.log(holdNum, storedNum); //testing
}

--


</div><!--EndFragment-->
</body>
</html>
```

multiply and divide where simple to add

html
```javascript
	<button class="funButton" onclick="back()">←</button>
	<button class="funButton" onclick="MathNum('div')">÷</button>
    
	<button class="numButton" onclick="num(7)">7</button>
	<button class="numButton" onclick="num(8)">8</button>
	<button class="numButton" onclick="num(9)">9</button>
	<button class="funButton" onclick="MathNum('mut')">x</button>
```

js
```javascript
  else if(type === "mut"){
	console.log(holdNum, '* ', storedNum); //testing
	storedNum = storedNum * holdNum;
  }
 
  else if(type === "div"){
	console.log(holdNum, '/ ', storedNum); //testing
	storedNum = storedNum / holdNum;
  }
```