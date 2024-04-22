## Apr 13, 2024
Although it was pretty late by now, I managed to finish the guide for saving yourself out of the sticky AWS situation where people got locked out of their instance using a misconfigured firewall that blocks ssh access or the lost of PEM files, which could only solve by create a new instance and switch volumes. Anyways, it was finished

## Apr 15, 2024
Questions
1) If a value is Copyable (implementing the Copy trait) or is a primitive type, can it always be *moved* (ownership can be transferred in a function call)? primitive types like i32 are inherently copyable
I don't think they're inherently the same, since copying is just giving the variable a reference, and moving is changing ownership. It can be transferred in a function call but that doesn't mean they're the same as Copying

2) Can we fix the Move/Copy error by passing a reference, "borrowing" ownership, and then returning it to the caller?
I think so, we can technically "borrow" ownership for this

3) If so, how would you change the code below to use references?
Change the argument in line 38 and use shadow in the function to assign a different variable

## Apr 17, 2024
Today, we got to go outside and touch some grass, doing some small activities about gradient descent. It was fun, I understand more about how it works with the new epoch system unlike what we did a year ago. Timothy gave us a thought about what happens if we choose multiple starting points, I think it would be easier to approach to the minimum where it works best. 

## Apr 18, 2024
Today, we chose to assign ourselves to prototype 4, where we checked all the dependencies missing and trained our data, currently so far, we have 5 epochs running, with each increasing around 3-4% accuracy

Around the 10-11 epoch, we notice a slight decrease in the accuracy but then it goes back up again

it's over 3 pm and the training doesn't finish yet. we're currently at the 21-22 epochs now, the maximum cap we set is 50, and we're not even finishing halfway through

I estimate that we took at least 4 more hours to finish the iteration

This is how much we got so far:
```
Epoch 0: 4020 / 10000
Epoch 1: 5030 / 10000
Epoch 2: 5107 / 10000
Epoch 3: 5453 / 10000
Epoch 4: 5970 / 10000
Epoch 5: 5978 / 10000
Epoch 6: 6129 / 10000
Epoch 7: 6135 / 10000
Epoch 8: 6240 / 10000
Epoch 9: 6163 / 10000
Epoch 10: 6265 / 10000
Epoch 11: 6356 / 10000
Epoch 12: 6787 / 10000
Epoch 13: 6906 / 10000
Epoch 14: 6861 / 10000
Epoch 15: 6906 / 10000
Epoch 16: 7168 / 10000
Epoch 17: 7321 / 10000
Epoch 18: 7119 / 10000
Epoch 19: 7475 / 10000
Epoch 20: 7539 / 10000
Epoch 21: 7354 / 10000
Epoch 22: 7672 / 10000
Epoch 23: 7472 / 10000
Epoch 24: 7540 / 10000
Epoch 25: 7661 / 10000
Epoch 26: 7684 / 10000
Epoch 27: 7664 / 10000
Epoch 28: 7661 / 10000
Epoch 29: 7658 / 10000
```

## Apr 22, 2024
This is what we did for today, identifying Strings type

```
fn string_slice(arg: &str) {
    println!("{}", arg);
}
fn string(arg: String) {
    println!("{}", arg);
}

fn main() {
    string_slice("blue");
    string("red".to_string());
    string(String::from("hi"));
    string("rust is fun!".to_owned());
    string("nice weather".into());
    string(format!("Interpolation {}", "Station"));
    string_slice(&String::from("abc")[0..1]);
    string_slice("  hello there ".trim());
    string("Happy Monday!".to_string().replace("Mon", "Tues"));
    string("mY sHiFt KeY iS sTiCkY".to_lowercase());
}
```