AI HW 08

Attention Mechanisms: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/709018f2-db59-4f19-a815-b62e180bdf20)


Example of self-attention: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0ed0898f-6015-4d4d-b2c1-0a0cfa01cb35) <br>
outputs a context vector. Can be considered as an enriched embedding vector.<br>
Q. How is it computed?<br>
A. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/628042a6-d857-4bbb-a966-6da8f4bd7bd9)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/79de4151-432c-46ce-9c48-62b9b49e86e1) <br>
in the example above, we calculate the attention score for each embedded token based on a selected embedded query token X^2

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/df9d873f-831f-424e-87ce-2eb2e326f40c)

### Dot Product
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/b3586cae-9f6a-49cf-812b-70e53187ef10) <br>
Example: (x1 * y1) + (x2 * y2) + (x3 * y3)


### Next,
**Attention weights** are obtained by **normalizing** the **attention scores**: <br>

### Then, (we calculate the context vector)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/90d78779-e5c5-4bdd-ad5e-b72e0daa94b1) <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6ccaa8ec-6c47-4231-bb38-31fb2617458c)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/bdc86cdf-665d-4fc9-b6da-2be9cc24dbd4)

## 3.4 Implementing Self-Attention with Trainable Weights
