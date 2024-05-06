# Software Construction, Spring 2024
Week 06 Afternoon

## Lab


### Step 0:

* Copy from `sc-24sp/assignments/ppham/city-addresses` to your assignments directory

```
<repo_dir>/sc-24sp/assignments/<your_github_username>/week6
```

[You can examine the changes from this morning](https://github.com/TheEvergreenStateCollege/upper-division-cs/pull/1482)

[Create a dev diary entry](https://github.com/theevergreenstatecollege/upper-division-cs/wiki#developer-diaries) to document your steps below.

### Step 1: 

Iterate over the `addresses` HashMap and print them out.

Verify that your address generator works by

#### Print size of HashMap

In your `main` function, print out the size of the addresses, the number of Streets, and the number of Avenues.
Why is this consistent with the city you randomly created on that run?



### Step 2: Verify the Generated Addresses

Look at three or four generated addresses by iterating through your `addresses` hashmap, both the value (String)
and the key (coordinate of `(usize,usize)`).




### Step 3: Reset Address Counter to Zero for Each Road

Right now all Street Numbers are cumulative in the city.
We start at `0` and never reuse this number within the whole city.

In actual addresses of cities, the address number "100" could be used multiple time.

Modify your implementation so that the address counter for each road (street or avenue) resets to 0, so that address numbers
are reused.

Like in the previous step, look at three or four generated addresses by iterating through your `addresses` hashmap, both the value (String)
and the key (coordinate of `(usize,usize)`). Print them out, copy and paste these values into your dev diary,
and explain how it shows that the address counter is being reset between roads.
