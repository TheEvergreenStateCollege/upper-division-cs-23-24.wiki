Goal:<br>
* Allow user to add songs to a list of songs, and also to the database<br>
<br>
Approach:<br>
* user fills out fields: name, URL, and tag, in a form, then "clicks" submit button.<br>
<br>
I need:<br>
* a form with inputs with labels, and a button.<br>
* an unordered list for the songs.<br>
* a script to add list items to the list as songs are added<br>
* a script to add songs to the database<br>

I'm going to follow the list in order, so first I'll start with making a form:<br>
<br>
I made a form in html with text inputs and a submit button. Each input has a label.<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/2a14812b-a3d1-461e-b8e0-86e9b625885e)
<br>
Here is what it looks like on the website:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/bc86ee95-1d38-444b-8adf-e8e30f807570)
<br>
Next I need an unordered list of songs:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/82d94ec6-759f-4b3d-bc5f-7db60851d66b)
<br>
Now I need a script to add songs to the list when they are created. Songs are created when the form is submitted, i.e. when the button is clicked or the user presses enter while selecting an input field; so I'll use a "submit" event to listen. This will call the function/functions for the next two parts.<br>

When "submit" event occurs:<br>
1. create list item element and append to list: "songs-list"
2. new element text = nameInput.innerText?
