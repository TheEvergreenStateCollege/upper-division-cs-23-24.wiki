![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/7f1d5f74-016a-4044-8fce-5a9db7978b9b)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/07200ad4-af92-49f4-abf4-a1993bf2496d) <br>
the query is a word and we want to find out how important the other words in the sentence are, related to the query.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/4fe69b18-72f5-4873-83a6-771c70c9ad04)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ba424465-5bfe-4df8-95b1-decc2b4e2f98) <br>
init -- initializes weight matrices for W_query, W_key and W_value. <br>

forward -- we compute context vectors by first multiplying **queries** and **keys**, which outputs attention scores, then we normalize these scores using softmax. Then we create a context vector by weighing the **values** using our attention scores as weights
