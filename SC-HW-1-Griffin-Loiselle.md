# SC HW 1
Griffin Loiselle

## Rustlings:

***

How do I **compile** rust code? <br>
rustc name.rs <br>
-compiles the file <br>

./name <br>
-executes file <br>

Example: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/808f95fe-5d47-463e-839e-f3df5dfd8f21) <br>


***
### Variables:

Variables 5 has two interesting errors: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/4b3738f0-1cee-49dc-8522-83897faa940e)
Here is the code: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/85c63602-7db7-4c50-8c30-c2388af20d06)
<br>
For the first error there is a type mismatch. The variable number is assigned an integer value, and then is reassigned the value of an integer. This brings up another error; the variable number is not mutable, so it should not be able to have its value reassigned. <br>
First I'll make the variable mutable. Then I'll cast the number three to be a string. To do this I can add quotes around the 3 to make it a string, or I could call the .to_string() method on 3. Note: adding parentheses doesn't technically cast it to integer, instead it assigns the value as a string initially. <br>
<br>
Now for the second error: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/2b4ddad4-4e18-48d0-b05c-ff48281e3804) <br>

A string and an integer are being added together, so we receive type mismatch error. <br>
I believe if I cast the int to a String that the values will be appended, so that won't work. Instead I'll need to cast the variable number to an integer. I'm wondering if this will work. I don't know how casting works with owner ship. <br>
<br>
I used the hint command and it seems my approach is off. They want me to use shadowing: https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html#shadowing <br>
<br>
**Shadowing** is when you create a variable with the same name as another variable. The compiler refers to the second variable from that point forth. <br>
<br>
So I'm going to reapproach the problem using shadowing. <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/52e59687-1f08-4e93-a31f-42aba854bbec)
<br>
<br>
In Variables6 I learned two things:
* constants can be declared in any scope, including globally
* the type must be stated


***

### Functions

In Rust you can specify a return type using -> <br>
Also Rust automatically returns the last expression in a function if not specified. <br>
Note: take off the semi colon of the last expression


***

### If


***

### Primitive Types

How do I create an **array**? <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3ffc9ef4-2478-43f3-8ea2-fadfa52f2fb2) <br>
This solution would take a lot of time to make if there are 100 elements, so how can I create an array with 100 elements? <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/999d9396-b79a-41c1-b2e1-775a8c5ebc59) <br>
This solution ^^ also has the same problem as above. <br>
<br>
So here is a solution where I can populate each element in the array with the same value. This way I don't have to manually assign each element a value. <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a6268dd7-8632-46a1-81d9-192cf7ab931b) <br>

How would I loop through an array and assign each element a value?
Would the array need to be mutable? <br>

The Slice Type: <br>
-A way to reference a contiguous sequence of elements in a collection <br>
-a type of reference, so it does not have ownership <br>




***

### Vecs
