-- 3/12/24 --
Today I did some work on my project. Currently I am figuring out how to get the csv -> js -> html pipeline going.
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/146136375/73fdc4c4-b9dd-40e4-b9ab-06bca9ad23c5)

```
body {
    background-color: black;
    background-image: url(../images/orange.jpeg);
    background-size: cover;
}
.title {
    left: 50%;
    top: 15%;
    -webkit-transform: translate(-50%,-20%);
    transform: translate(-50%,-20%);
    position: absolute;
    color: rgb(190, 73, 0);
	font-family: "TrattatelloManual", fantasy;
    font-size: 80px;
}
.date {
    position: absolute;
    left: 50%;
    top: 50%;
    width: 50%;
    height: 50%;
    -webkit-transform: translate(-50%,-50%);
    transform: translate(-50%,-50%);
    color: white;
}
.date-center {
    position: absolute;
    left: 50%;
    top: 50%;
    -webkit-transform: translate(-50%,-50%);
    transform: translate(-50%,-50%);
    color: white;
}
.backdrop {
    mix-blend-mode: multiply;
    position: absolute;
    left: 50%;
    top: 50%;
    -webkit-transform: translate(-50%,-50%);
    transform: translate(-50%,-50%);
    width: 50%;
    height: 50%;
    background-color: rgb(80, 80, 80);
    opacity: 0.5;
}

.centered {
    position: absolute;
    left: 50%;
    top: 30%;
    text-align: center;
    -webkit-transform: translate(-50%,-50%);
    transform: translate(-50%,-50%);
    font-size: 40px;
}
.backdrop-outline {

    outline: 5px solid rgb(255, 119, 0);
    position: absolute;
    left: 50%;
    top: 50%;
    -webkit-transform: translate(-50%,-50%);
    transform: translate(-50%,-50%);
    width: 50%;
    height: 50%;
}
```

--6/16/24

I finished the calculator. It works as intended, including the backspace key. The code is probably a bit inefficient, but it's nothing world ending. Implementing the calculator was a bit easier than I expected, to be honest, as implementing the order of operations wasn't actually that hard.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/146136375/16f77344-58cb-4f9e-893b-d4e3956a4d2d)

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="calc.js"></script>
    <link rel="stylesheet" href="calc.css">
</head>
<body>
    <div class = "calculator">
        <div class = "clearbutton">
          <text>C</text>
          </div>
        <div class = "dividebutton">
          <text>/</text>
          </div>
        <div class = "multiplybutton">
          <text>X</text>
          </div>
        <div class = "addbutton">
          <text>+</text>
          </div>
        <div class = "subtractbutton">
          <text>-</text>
          </div>
        <div class = "onebutton">
          <text>1</text>
          </div>
        <div class = "twobutton">
          <text>2</text>
          </div>
        <div class = "threebutton">
          <text>3</text>
          </div>
        <div class = "fourbutton">
          <text>4</text>
          </div>
        <div class = "fivebutton">
          <text>5</text>
          </div>
        <div class = "sixbutton">
          <text>6</text>
          </div>
        <div class = "sevenbutton">
          <text>7</text>
          </div>
        <div class = "eightbutton">
          <text>8</text>
          </div>
        <div class = "ninebutton">
          <text>9</text>
          </div>
        <div class = "zerobutton">
          <text>0</text>
        </div>
        <div class = "enterbutton">
          <text>Enter</text>
        </div>
        <div class = "display">
        0
        </div>
        <div class = "backbutton">
        <=
        </div>
      </div>
</body>
</html>
```

```
.calculator {
    background-color: blue;
    position: absolute;
    top: 50%;
    left: 50%;
    height: 400px;
    width: 300px;
    transform: translate(-50%, -50%);
  }
  .clearbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 22.5%;
    left: 20%;
    height: 55px;
    width: 115px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .dividebutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 22.5%;
    left: 90%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .multiplybutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 37.5%;
    left: 90%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .addbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 52.5%;
    left: 90%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .subtractbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 67.5%;
    left: 90%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .enterbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 82.5%;
    left: 80%;
    height: 55px;
    width: 115px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .zerobutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 82.5%;
    left: 50%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .onebutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 37.5%;
    left: 30%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .twobutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 37.5%;
    left: 50%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .threebutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 37.5%;
    left: 70%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .fourbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 52.5%;
    left: 30%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .fivebutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 52.5%;
    left: 50%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .sixbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 52.5%;
    left: 70%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .sevenbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 67.5%;
    left: 30%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .eightbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 67.5%;
    left: 50%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .ninebutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 67.5%;
    left: 70%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .backbutton {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: orange;
    position: absolute;
    top: 22.5%;
    left: 70%;
    height: 55px;
    width: 55px;
    transform: translate(-50%, -50%);
    text-align: center;
    font-size: 40px;
  }
  .display {
    display: flex;
    justify-content: right;
    align-items: center;
    background-color: lightblue;
    position: absolute;
    top: 7.5%;
    left: 50%;
    height: 55px;
    width: 295px;
    transform: translate(-50%, -50%);
    text-align: right;
    font-size: 40px;
  }
```

```
let calc 
let zero
let one
let two 
let three 
let four 
let five 
let six 
let seven 
let eight 
let nine 
let display

let numbers = []
let operators = []

function load() {

    calc = document.getElementsByClassName("calculator")[0]

    zero = calc.getElementsByClassName("zerobutton")[0]
    one = calc.getElementsByClassName("onebutton")[0]
    two = calc.getElementsByClassName("twobutton")[0]
    three = calc.getElementsByClassName("threebutton")[0]
    four = calc.getElementsByClassName("fourbutton")[0]
    five = calc.getElementsByClassName("fivebutton")[0]
    six = calc.getElementsByClassName("sixbutton")[0]
    seven = calc.getElementsByClassName("sevenbutton")[0]
    eight = calc.getElementsByClassName("eightbutton")[0]
    nine = calc.getElementsByClassName("ninebutton")[0]

    add = calc.getElementsByClassName("addbutton")[0]
    subtract = calc.getElementsByClassName("subtractbutton")[0]
    divide = calc.getElementsByClassName("dividebutton")[0]
    multiply = calc.getElementsByClassName("multiplybutton")[0]

    back = calc.getElementsByClassName("backbutton")[0]
    clear = calc.getElementsByClassName("clearbutton")[0]
    
    enter = calc.getElementsByClassName("enterbutton")[0]

    display = calc.getElementsByClassName("display")[0]
    
    zero.addEventListener("click", function() {
        action("number","0")
    })
    one.addEventListener("click", function() {
        action("number","1")
    })
    two.addEventListener("click", function() {
        action("number","2")
    })
    three.addEventListener("click", function() {
        action("number","3")
    })
    four.addEventListener("click", function() {
        action("number","4")
    })
    five.addEventListener("click", function() {
        action("number","5")
    })
    six.addEventListener("click", function() {
        action("number","6")
    })
    seven.addEventListener("click", function() {
        action("number","7")
    })
    eight.addEventListener("click", function() {
        action("number","8")
    })
    nine.addEventListener("click", function() {
        action("number","9")
    })
    add.addEventListener("click", function() {
        action("operator","add")
    })
    subtract.addEventListener("click", function() {
        action("operator","subtract")
    })
    divide.addEventListener("click", function() {
        action("operator","divide")
    })
    multiply.addEventListener("click", function() {
        action("operator","multiply")
    })
    enter.addEventListener("click", function() {
        action("operator","enter")
    })
    back.addEventListener("click", function() {
        action("key", 1)
    })
    clear.addEventListener("click", function() {
        action("key", 0)
    })
}
document.addEventListener("DOMContentLoaded",load)

function operation(index, operation) {
    let num3
    if (operation == "multiply") {
        num3 = numbers[index] * numbers[index+1]
    } else if (operation == "divide") {
        num3 = numbers[index] / numbers[index+1]
    } else if (operation == "add") {
        num3 = numbers[index] + numbers[index+1]
    } else if (operation == "subtract") {
        num3 = numbers[index] - numbers[index+1]
    }
    num3 = Math.floor(num3)
    numbers.splice(index, 1, num3)
    numbers.splice(index+1,1)
    operators.splice(index,1)
}

function evaluate() {
    for (let i = 0; i < operators.length; i++) {
        if (operators[i] == "multiply") {
            operation(i,"multiply")
        } else if (operators[i] == "divide") {
            operation(i, "divide")
        }
    }
    for (let i = 0; i < operators.length; i++) {
        if (operators[i] == "add") {
            operation(i,"add")
        } else if (operators[i] == "subtract") {
            operation(i, "subtract")
        }
    }
    return numbers.pop()
}

function action(action, val) {
    if (action == "number") {
        if (display.innerText == "0") {
            display.innerText = val
        } else {
            display.innerText = display.innerText + val
        }
    } else if (action == "operator"){
        numbers.push(Number(display.innerText))
        if (val == "enter") {
            display.innerText = evaluate().toString()
        } else {
            operators.push(val)
            display.innerText = "0"
        }
    } else if (action == "key") {
        if (val == 0) {
            display.innerText = 0
            numbers = []
            operators = []
        }
        if (display.innerText == "0") {

        } else {
            if (display.innerText.length == 1) {
                display.innerText = "0"
            } else {
                display.innerText = display.innerText.replace(/.$/,"")
                if (display.innerText == "-") {
                    display.innerText = "0"
                } 
            }
        }
    }
}
```