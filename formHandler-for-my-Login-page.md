## NMac Dev Diary

## Rust soo..o far, <br>
4/15/2024

What I like about Rust is that when you start a new project with the following command in the WSL terminal: 
```
cargo new project-01
```
'cargo' being Rust's project manager.<br>
'new' means to build the directory.<br>
'project-01' is the name of the project we want to build.<br>
Rust builds a working directory based on the name you give it. The directory offers the .toml, .lock, and
src directory with the ```project-01.rs```<br> file. <br>

![Screenshot (502)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/76b489db-524c-4a2b-8c75-31c2ebc63308)


## 04/23/2024
### Rustlings...
I cloned the rustlings git repo through my WSL terminal. While using VS code, none of the <br> 
```rustlings run exercisename.rs``` or``` rustc exercisename.rs``` followed by ```./exercisename.rs```commands worked.<br>
I recieve a rustlings command not found...<br>

next I ran this command ``` cargo install --path . ```<br>
While still in my Windows VS code environment, through the WSL Ubuntu terminal...<br>

it appears I was able to set up the Rustlings Git repository.
```
⚠️  Compiling of exercises/00_intro/intro2.rs failed! Please try again. Here's the output:
error: cannot find macro `printline` in this scope
  --> exercises/00_intro/intro2.rs:11:5
   |
11 |     printline!("Hello there!")
   |     ^^^^^^^^^ help: a macro with a similar name exists: `println`
  --> /rustc/25ef9e3d85d934b27d9dada2f9dd52b1dc63bb04/library/std/src/macros.rs:138:1
   |
   = note: similarly named macro `println` defined here

error: aborting due to 1 previous error
```
This let me know that ```rustlings verify```'s path was set and the ```rustlings``` commands should work now.<br>


## 04/28/2024
Continuing to work through the Rustlings exercises. <br>
![Screenshot (519)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/def6ac4f-9afd-42ea-8f2b-653e9057a63d)



_______________________________________________________________________<br>
## formHandler.py
The issue I was having in this Python login formHandler was coming up with how I was going to track a user login session. 

```
from flask import Blueprint, request, redirect, url_for, flash, render_template, session
from werkzeug.security import generate_password_hash, check_password_hash
import os
import csv
import bcrypt

# Define the blueprint
form_handler = Blueprint('form_handler', __name__, template_folder='templates')

resources_dir = os.path.join(os.getcwd(), 'resources')
csv_file_path = os.path.join(resources_dir, 'users.csv')

def ensure_resources_dir_exists():
    if not os.path.exists(resources_dir):
        os.makedirs(resources_dir)

def user_exists(email):
    """Check if user already exists"""
    with open(csv_file_path, 'r', newline='') as file:
        reader = csv.DictReader(file)
        for row in reader:
            if row['Email'] == email:
                return True
    return False

@form_handler.route('/create-profile', methods=['POST'])
def createprofile():
    ensure_resources_dir_exists()
    if not os.path.isfile(csv_file_path):
        with open (csv_file_path, 'w', newline='') as file:
            writer = csv.writer(file)
            writer.writerow(['First Name', 'Last Name', 'Email', 'Password'])

    email = request. form['email']
    if user_exists(email):
        flash('Email already exists. Please use a different email.', 'error')
        return redirect(url_for('form_handler.login'))

    password = request.form['password'].encode('utf-8')
    hashed_password = bcrypt.hashpw(password, bcrypt.gensalt()).decode('utf-8')

    with open(csv_file_path, 'a', newline='') as file:
        writer = csv.writer(file)
        writer.writerow([
            request.form['firstName'],
            request.form['lastName'],
            email,
            hashed_password
        ])

    flash('Profile created successfully!', 'success')
    return redirect(url_for('main_menu'))

@form_handler.route('/login', methods=['POST'])
def login_post():
    email = request.form['email']
    password = request.form['password'].encode('utf-8')

    authenticated = False  # Flag to track authentication status
    with open(csv_file_path, 'r', newline='') as file:
        reader = csv.DictReader(file)
        for row in reader:
            if row['Email'] == email and bcrypt.checkpw(password, row['Password'].encode('utf-8')):
                authenticated = True  # User is authenticated
                break  # Exit loop since user is found and authenticated

    if authenticated:
        # Implement user sessions
        session['user_email'] = email  # Store the user's email (or another identifier) in the session
        flash('Login successful!', 'success')
        return redirect(url_for('main_menu'))  # Ensure this is the correct endpoint, i think :| yay it worked
    else:
        flash('Invalid email or password', 'error')
        return redirect(url_for('form_handler.login'))

@form_handler.route('/login', methods=['GET'])
def login():
    return render_template('login.html')

@form_handler.route('/logout', methods=['POST'])
def logout():
    session.pop('user_email', None)  # Remove the user Identifier from the session
    return redirect(url_for('index.html'))
```

![Screenshot (479)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/f175a632-0b50-42bb-8044-46ef29d200d6)


Using the Email address the user submitted, I my python script ``` login_post(): ``` function to use the email address to authenticate the user. <br>
Next, as the user logs into the web-app the bcrypt checks the password via the stored csv data to validate and create a session token.<br>
todo: implement a way that once the user clicks a logout button, they are correctly logged out and the session is closed.

Currently once the user clicks the logout button they are logged out and returned to the my index page, but the end of the user's session is not logged. 
![Screenshot (483)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/301998fa-eb41-42a3-8ef8-2c14384ee9b1)

