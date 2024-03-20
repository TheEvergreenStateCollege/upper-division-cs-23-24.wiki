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
2. new element text = nameInput.innerText?<br>
<br>
I'm stuck.. I'm getting this error when trying to load the script in my html page: 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/b55c1050-44ff-482f-9fdc-36ebe808c6dc)
<br>
Both the html file and the javascript file are in the same directory. Here is the script tag in my html page: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6689d70b-e101-4b4c-8f79-4eb39d401612)<br>
I put the script tag in the line before the closing body tag.<br>
<br>
I'm going to go grab a Pepsi, and I'll be back..<br>


***


I'm pivoting to work on something else. Instead I'm going to work on connecting my login form and create user form with my login and create new user routes/handlers.<br>
-I realized that my JavaScript files are getting 404 errors in all of my html pages, so it might be something global? Or my assumptions about paths are completely off.<br>
<br>
For now I'll just work in-line.

How it's going to work:<br>
* When you submit the form 

I already have a function to create new users...<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1458ee2c-273b-45ef-a5ab-db6a116101f6)
<br>




I am working on the form to login:<br>
When I submit the form I want it to post the username and password to the /signin route. <br>
I'm encountering an issue where the form auto submits when I load the page?<br>
Here is the problem:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ea1fca13-ee7c-4e06-9083-1a5de8c06bba)
<br>
.. I realized that I was just refreshing the browser, and the browser URL was set to the IP:port/signin, instead of just being IP:port, so i.e. I was using the get method on the /signin route. I still am encountering the error from the picture, however, the page does load. <br>

So it seems that the problem is that nothing is submitted in the body for the username. If I add stuff to the input maybe it'll work.<br>
It did not work...<br>

Here is a pic of model User:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ef516198-ff02-43e1-b38c-6c6e6d14af17)

and here is a pic of user.ts, specifically the signin function:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/c3e57147-c8f4-4d16-8119-7fe16c8b9836)
<br>
I think I figured it out! So I need a username field in the body of my POST request. I realized that the input field in the form was named userNameInput instead of username. This name is used as the name for the body field too, so I changed it to username. I'm not sure if it fixed the problem, but now I'm getting a new error: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/bafa0078-9634-4857-a32d-b66437009bdd)
<br>
This error seems to be related to password, so I adjusted the name of the password input to password, and oila, it works! <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/5cfb7108-820a-4350-b510-e732b2c75fed)
<br>
This is a major win, I'm going to celebrate by eating breakfast.

***

Alright, I've gotta keep moving.. next lets setup create new user. I need to set the form attributes: method and action, then I need to change the names of the inputs to username and password. Will this conflict with the other form? <br>
Also to note, I'm not handling errors yet, so if someone creates a duplicate user then the server crashes. <br>

Now that I have the tokens let me check if any of the protected paths work. I hopefully should be able to create a song now.<br>
Here is an example request using thunderclient: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f7accdda-4bb7-4de3-8e20-d7a605370a44)
<br>
and here is a picture of the authorization header: <br>
<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/991042ae-6117-4e16-9dae-6304ef239154)
<br>
When someone signs in or creates a new user, they should be redirected to index.html, and should be given a token. I'm going to use res.json({token}) res.sendfile("index.html") to redirect the user to the homepage. 
<br>

how do I set request.headers.authorization in a post request?<br> 
I commented out the line 
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/b985ba5f-5148-4d15-a08f-32f94be582c7)



When I call the route /api, it first calls the protect function, which checks for a token within the authorization header field. So when I send the request, I need to make sure I include the token in the authorization header field.<br>
Where do I make the call? <br>


***

Today I'm working on setting up a domain and TLS certificate. <br>
I've run into this error: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/df9518ff-671f-46ce-a9f7-911c69b2a9c0)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a2d1216a-0792-4578-8c7f-4e96292d83f7)
<br>
I had to rerun the curl command to setup a domain specifically for www.moodmusic.arcology.builders. I only had run this command for moodmusic.arcology.builders. Then I reran the certbot command: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/cce022fb-8af4-4c80-a320-6754c29caf94)



