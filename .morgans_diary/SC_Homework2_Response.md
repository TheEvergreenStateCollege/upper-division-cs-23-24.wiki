### SC Homework Week 2
_Link to [original assignment](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/SC%E2%80%90Homework%E2%80%9002)_
***

5.1.
<table>
<tr>
<td>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f9114b58-0244-4319-9e1e-0d000d7d9063" width=400/></td>
<td>The program compiles and the output will be 2, because on line 9 b takes ownership of a.x. </td></tr>
<tr>
<td>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f9114b58-0244-4319-9e1e-0d000d7d9063" width=400/>
</td>
<td>The program compiles and the output is 2 3, because by using the & operator, in lines 8 and 9 the value is being borrowed by making a referance. This is possible because p is mutable.</td>
</tr>
</table>

5.2
<table>
<tr>
<td>
            <img src="" width="400"/>
        </td>
        <td>
            On line 8, rect1 is instantiated as an immutable object, then on line 13 a calls area(). The function doesn't take a reference as an argument, but a Rectangle object itself. This results in the ownership being passed to the function (I'm not sure if that's the right way to word that). As a result when rect1 is called again on line 14, the program would encounter an error preventing compilation.
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Display and Debug are traits objects can implement, allowing them the functionality provided by the trait. Debug allows us to present errors, whereas Display allows us to print out the object. That's why Display is for an end-user, but Debug is for internal use. 
        </td>
    </tr>
</table>




5.3A
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            There isn't a constructor keyword, so the developer has the option to make their own. The context states that the function name "new" is a common choice.
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            This program doesn't compile. The implementation would have worked defined outside the main function, for the type Point, but not for the variable p which holds an instance of Point. 
        </td>
    </tr>
</table>



5.3B
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The use of the &self parameter within a trait's function definition refers only to immutable refernces. However, this still compiles and allows us to find the length of the mutable vector v because the function is reborrowing the reference to the vector as an immutable reference, instead of a mutable one. 
        </td>
    </tr><tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The use of a reference in the incr_v2 function is idiomatic, because it does not take ownership of that instance of Point. 
        </td>
    </tr><tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The value of p.0 is 0 when p is instantiated, then the tuple item in index 0 is increased in the incr_x function which calls a mutable reference to self. 
        </td>
    </tr><tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The variable x contains a mutable reference to the Point struct 'p' to access the value of x. This means that this reference is live when x is called on line 16, preventing access to p.y because x has now consumed ownership.  
        </td>
    </tr>
</table>


6.2 
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            This passes the compiler. The second arm "Location::Range(_, n) => n" is true, so variable n takes the second value of the tuple, 5. This is printed. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Similar to unwrap, this function attempts to return an object wrapped within the Option type. Instead of throwing an error in the case of a None value, an action "other" is executed instead. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            When the second match arm is called without the match statement using a reference to x, and without the use of a placeholder, ownership is consumed and x becomes inaccessible on the successive line.</td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Both functions have the same functionality, implemented with different syntax. 
        </td>
    </tr>
</table>

Chapter 6

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f8cd8768-1cd1-460a-88ca-9d115362ee7d" alt="6.1" width="400"/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/bd0af6b4-35c2-4599-afa0-a3fd5f8dcb08" alt="6.2" width="400"/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/49b46674-4e02-4d6f-a84c-8ed380f23f7f" alt="6.3" width="400"/>
6.1
<table>
    <tr>
        <td>
            <img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f8cd8768-1cd1-460a-88ca-9d115362ee7d" alt="6.1" width="400"/>
        </td>
        <td>
            Why? 
        </td>
    </tr>
    <tr>
        <td>
            <img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/bd0af6b4-35c2-4599-afa0-a3fd5f8dcb08" alt="6.2" width="400"/>
        </td>
        <td>
            Why?
        </td>
    </tr>
    <tr>
        <td>
         <img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/49b46674-4e02-4d6f-a84c-8ed380f23f7f" alt="6.3" width="400"/>
        </td>
        <td>
            Why?
        </td>
    </tr>
</table>

6.3
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            In this case "if let" makes the most sense, since there is only one condition to check. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Since there are multiple values paired with unique actions (return statements), a match statement is the most suitable choice. 
        </td>
    </tr>
</table>

7.1 
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Packages contain crates. Crates contain modules. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            main.rs, lib.rs and bin/alt.rs each produce creates. main.rs and bin/art.rs produce binary crates, however, and lib.rs produces a library crate. 
        </td>
    </tr>
</table>

7.2
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Modules are effective for organization during compile-time. They do not speed up or effect runtime performance.      
        </td>
    </tr>
</table>

7.3
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The crate is the root, so the start of the absolute path to an item in the current crate is either the name of the crate or the keyword crate. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The module bar is private, and while the function within it is marked public the scope of that visibility only applies within the scope of the private module. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Because module bar is public, the value of the public function b contained within bar is accessible from the root "foo".
        </td>
    </tr>
</table>

7.4
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            The keyword "use" lets us refer to the path once, so that we may reduce verbosity in our code. 
        </td>
    </tr>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            From main, we cannot access b. We can access a using the full path including the parent module (parent::a), or because a "use" statement is included, we can just refer to it directly: a. Because c is contained in child, and child is also given the alias 'alias', we can use three paths. parent::child::c, child::c, and finally alias::c. 
        </td>
    </tr>
</table>

7.5
<table>
    <tr>
        <td>
            <img src="" width="400"/>
        </td>
        <td>
            Because foobar is the name of our package (visible at the root of the tree), and it contains the crate engine.rs which contains run, the resultant path is foobar::engine::run. 
        </td>
    </tr>
</table>



<details>
  <summary>Chapter 5</summary>
<details>
  <summary>5.1</summary>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/1796f2c1-e10c-4555-9e5f-f748fb5eb316" width=400/>

</details>
<details>
  <summary>5.2</summary>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/0823b792-c8a3-418a-b7f8-34cbc37b6309" width=400/>
</details>
<details>
  <summary>5.3A</summary>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f5c1a4b7-a897-4db9-8224-d2c84481030d" width=400/>
</details>
<details>
  <summary>5.3B</summary>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/a3aaf4bd-b8f5-4c01-a6bb-2cdf814604a9" width=400/>
</details>

</details>


<details>
  <summary>Chapter 6</summary>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f29c96bc-8426-4709-b137-1cb7073613ca" width=400/>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/221da53c-a3d6-4af5-829c-9f48607b40d9" width=400/>

<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/c0ebca54-216d-4d79-b984-e9071d89d1f2" width=400/>
</details>

<details>
  <summary>Chapter 7</summary>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/9176b73c-a6a9-4807-a790-c6fe647171b7" width=400/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/47f48470-ff51-44d3-af47-d02b7995e760" width=400/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/a58a7517-e714-40bf-aa80-0aa7d7902a27" width=400/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/bd56d1ac-1fb2-4ce1-be28-4255d32edfd0" width=400/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f9114b58-0244-4319-9e1e-0d000d7d9063" width=400/>


</details>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/452adf2d-5971-4827-8b5d-e2ca8f1" alt="7.1" width="400"/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/b584a967-8ec4-42e9-bae6-4c07f3078959" alt="7.2" width="400"/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/f8cd8768-1cd1-460a-88ca-9d115362ee7d" alt="7.3" width="400"/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/ccc7b279-482f-442f-a544-e048a9764913" alt="7.4" width="400"/>
<img src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/74734235/49b46674-4e02-4d6f-a84c-8ed380f23f7f" alt="7.5" width="400"/>

:books: [return to diary homepage...]