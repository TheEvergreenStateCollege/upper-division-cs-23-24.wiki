# Chapter 8: Common Collections (Vector, 

https://canvas.evergreen.edu/courses/6250/assignments/119632

##  Vector
- a collection that stores values of the same type
- mutable

### Creating a Vector:
There are 3 ways to create a vector: <br>
1. <br>
   let v: Vec<i32> = Vec::new(); <br>

In this approach we specify the type of values stored in the vector. <br>
The Vec<T> specifies the type (i32 in the example, but it could be any type). <br>

2. <br>
   let v = vec![1, 2, 3];

In this approach we use the vec! macro, and we initialize the vector with values. <br>
The vector can assume that it is an i32 vector because the values are all integers. <br>

3. <br>
   let mut v = Vec::new(); <br>
   v.push(5);
In this approach we don't specify the type of value stored in the vector. <br>
Why don't we need to specify the value? <br>
A. Rust can infer the type when we push a value to it <br>
-note the mut keyword. It is required to **update** the vector.

### Updating a Vector:
You can use .push() to add values to a vector. <br>

Example: <br>
   v.push(5) <br>

v is a vector, and 5 is added to the vector <br>

### Referencing a Vector:
There are two ways: indexing and the **get** method. 

Example of indexing: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8cd24663-9f47-4a19-8d10-c716cd89bec8)


### Vector Quiz 1:
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a5194731-8309-4d99-9110-9afa82debf92)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0de5c533-9e69-4a7f-b1bc-c97024372751)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/e9685ce6-689b-4e64-bdb2-60c73ad5769f)


### Vector Quiz 2:

## Strings

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8e2a8765-73f1-4494-a594-238edec19a78)


