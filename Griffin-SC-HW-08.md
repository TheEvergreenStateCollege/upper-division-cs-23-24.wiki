### Closures

anonymous functions you can save in a variable or pass as an argument to other functions <br>

what is an anonymous function? I'm assuming it is a function without a name?

closures vs functions: <br>
* closures often don't require you to specify the type of parameters or return values
* closures are usually made for a specific situation instead of any arbitrary scenario

<img width="641" alt="Screen Shot 2024-06-19 at 5 36 15 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/531f783d-d281-4651-af3f-ffef80090719">

providing types for top level functions gives clarity, so why isn't this important for closures? Is it because of their specificity?

<img width="641" alt="Screen Shot 2024-06-19 at 5 38 52 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/44b68eb5-f21c-4268-a0c3-4c683575681e">

<img width="679" alt="Screen Shot 2024-06-20 at 3 38 12 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/9f6bd81b-e953-43cf-8223-720fc60ab4c5">

the program does not compile because s is moved by add_suffix, so when it is called it's invalid

<img width="679" alt="Screen Shot 2024-06-20 at 3 39 40 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6ca2c85e-5606-4aba-9c6f-319a08bfb217">

The output is "Hello" because the function prints s before calling the add_suffix function

<img width="679" alt="Screen Shot 2024-06-20 at 3 40 54 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3cf0d7bf-0cc9-45ad-a3a5-eb66752cee1f">

f is called multiple times, so fnonce won't work

<img width="679" alt="Screen Shot 2024-06-20 at 3 41 55 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/740a71ee-79e6-433f-a136-75b1f98d45ed">

I'm not sure why this is, but they say pipeline takes an immutable reference to self, therefore FnMut can't be called within pipeline, I'm assuming because it is mutable


### Iterators

example: <br>
    let v1 = vec![1, 2, 3]; 

    let v1_iter = v1.iter();

    for val in v1_iter {
        println!("Got: {}", val);
    }

<img width="731" alt="Screen Shot 2024-06-19 at 5 55 57 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1b519db0-2376-4d9b-a1b8-0030d53ae37c">

<img width="679" alt="Screen Shot 2024-06-20 at 7 59 05 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6b10813b-abc8-475a-bbf6-02754dd350bf">

.next() returns the next item and if there isn't one then it returns none, so the while loop works fine because 

<img width="735" alt="Screen Shot 2024-06-20 at 8 03 58 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f0c1d9d3-a810-48d3-8797-3eed5061a4bf">


