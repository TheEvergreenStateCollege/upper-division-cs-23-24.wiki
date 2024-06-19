### Closures

anonymous functions you can save in a variable or pass as an argument to other functions <br>

what is an anonymous function? I'm assuming it is a function without a name?

closures vs functions: <br>
* closures often don't require you to specify the type of parameters or return values
* closures are usually made for a specific situation instead of any arbitrary scenario

<img width="641" alt="Screen Shot 2024-06-19 at 5 36 15 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/531f783d-d281-4651-af3f-ffef80090719">

providing types for top level functions gives clarity, so why isn't this important for closures? Is it because of their specificity?

<img width="641" alt="Screen Shot 2024-06-19 at 5 38 52 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/44b68eb5-f21c-4268-a0c3-4c683575681e">



### Iterators

example: <br>
    let v1 = vec![1, 2, 3]; 

    let v1_iter = v1.iter();

    for val in v1_iter {
        println!("Got: {}", val);
    }

<img width="731" alt="Screen Shot 2024-06-19 at 5 55 57 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1b519db0-2376-4d9b-a1b8-0030d53ae37c">




