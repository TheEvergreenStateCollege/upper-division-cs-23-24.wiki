### SC Homework Week 6
_Link to [original assignment](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/SC%E2%80%90Homework%E2%80%9006)_
***

Chapter 08 and 09 Quizzes and Screenshots



8.1a
![8 1a](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/a9707c35-f3b8-45d7-92fa-52c241dd1159)

This program does not compile, because the reference to the vector (&mut v) held by the for loop prevents simultaneous modification of the whole vector. So, while the values held by the vector v are mutable within the scope, v itself cannot be mutated. 

8.1b
![8 1b](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/4a65f29a-b954-49c2-9100-15a028ddec93)

This program compiles with the output 5 5, because v2 is a vector of mutable references, whereas vector v holds immutable 32-bit integer types. In the for-loop beginning on line 4, v2 is populated to references with each value in v, so when its value is updated, the values in v are as well. 

8.2a
![8 2a](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/5a490ed7-7ada-4c50-9c18-bf94242a3fc1)

Rust is a worry-ward, and since there are multiple ways UTF-8 strings can be interpreted, and none of these interpretations are "default", it refuses to come up with a "default" indexing operation.

8.2b
![8 2b](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/2f0cfa86-4ad9-4867-9609-3839694c8ce1)

References to string slices are references to byte sequences, but the difference between the two in rust &str and &[u8], is the guarantee that the string slice will always be valid UTF-8.

8.3a
![8 3a](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/3318f2b5-9d9c-4a43-9874-246b25b7ce34)

Because the immutable variable v1 borrows a value of h on line 4, h cannot be mutated until the end of v1's lifetime (?).

8.3b
This 
![8 3b](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/1d4123c8-b406-48fa-bd10-c3a6d0010744)
program compiles, and the output is 5, the sum of the two indices of 'l': 2 and 3. Apparently, if there are multiple results of the get() function, an iterable container is returned and can still be unwrapped life an option (intead of each i needing to be unwrapped).

8.3.3
![8 3 3](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/3675f13d-21a6-4ea3-8473-80e9315d3f5a)

This solution had the least overhead and was the computationally speediest. The vector is not cloned, and no new vector is instantiated within the function. 

8.4.1
![8 4 1](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/0c4d7216-40e9-4a53-adb6-b88295729e57)

This was the best option becuase it didn't require the vector to be cloned, or for another vector to be instantiated and populated. Finally, this solution still uses a reference to the vector, preserving ownership. 

8.4.2
![8 4 2](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/05e45a2d-97f4-493c-b35e-ed045fa5ce6d)

The reason both of the selected options have undefined behavior is because each contained a vecotr with an element equal to 0. The option not selected only contained the value 1 for each element in the vector. 

8.4.3
On line 
![8 4 3](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/2f161745-26b1-4745-aef0-37b2de2239c9)
5, the programmer attempts to make a references to the mutable 

8.4.4
The compiler w
![8 4 4](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/cdac8751-6adb-451f-913a-81fc023ffd54)
ill not allow our vector v to be mutably borrow twice in the same line.

8.4.5
![8 4 5](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f6c45af3-9b9c-4123-9b42-fae37e6d751e)

This function causes an error when there's an odd number of elements in a vector because the program will try to access the same element when it reaches the middle. Because each of our options only has 2 elements, this isn't an issue - so none of them will caused undefined behavior. It is noted that one of the options stores the reference to the first item in vector v, then calls reverse on v while it's reference is still live. This would prevent compilation. 

8.4.6
![8 4 6](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/705ff9bd-c7d1-4437-bb79-b4158c14d6ea)

The selected option is the only one where the vector is not cloned, and no new vector is instantiated. Instead, it takes advantage of the unsafe keyword, which allows limited behaviors the compiler would otherwise reject. 

9.1.1
![9 1 1](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/2cb68e72-06d0-488c-8892-279ba76aa461)

The RUST_BACKTRACE variable allows us to see more information about what happened leading up to the error occurring. 

9.1.2
![9 1 2](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/1e7aa829-f86b-49de-87a7-8b42e2ac879d)

A panic will effectively stop your program from running, so a panic should not be called within the program - it is meant to communicate a serious issue to the developer or user. 

9.2.1
![9 2 1](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/e1cbf091-2f24-4aa8-ac25-b8c4cc7ca4a8)

Originally I selected an option similar to this in which the arm Err(err) matched err, without returning. However, this answer is correct because the function will begin returning and then unwinding the remainder of the stack when an error is thrown. 

9.2.2
![9 2 2](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/cf4fd3b1-244b-4262-a737-08553751de69)

If we had applied the .ok() method on the result type returned by File::open(), and the read_to_string result before using the ? operator, then this code would have compiled because it can only be used on Option types, not Result types. 

9.3.1
![9 3](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/e7df149c-f4f3-41a8-83ef-ce85c1eb5d4f)

Panic errors should only be thrown in cases where the error is unrecoverable - in this case, an incorrect user input is more appropriately corrected with output stating the parsing error, and the opportunity to retry input. 