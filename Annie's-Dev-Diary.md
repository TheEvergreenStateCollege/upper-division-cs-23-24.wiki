Placeholder text (sua trang nay them cua chi la duoc, nhan cai nut edit ben goc phai tren cung ay, sua xong thi nhan nut save page mau xanh la o goc phai duoi cung la duoc)

Great start, Annie (em co gang cho ket qua thanh cong nhe.)

# ## ### Homework 2 ### ## # ### ## #  

"let buffer = "0";
let runningTotal = 0;
let previousOperator = null;
const screen = document.querySelector('.screen');"

* buffer: Holds the current input value as a string.
* runningTotal: Keeps track of the cumulative total during calculations.
* previousOperator: Stores the last operator used in the calculation.
* screen: References the HTML element where the output is displayed.

------buttonClick------

'function buttonClick(value) {
    console.log(value);
    if (isNaN(parseInt(value))) {
        handleSymbol(value);
    } else {
        handleNumber(value);
    }
    rerender();
}'

* If the clicked value is symbol, it ==> handleSymbol.
* If the clicked value is a number, it ==> handleNumber.
* After that, it updates the display by calling rerender.

--------handleNumber-------

'function handleNumber(number) {
    if (buffer === "0") {
        buffer = number;
    } else {
        buffer += number;
    }
}'

* If the buffer is "0", it replaces it with the clicked number.
* Otherwise, it appends the clicked number to the buffer.

--------handleSymbol-------

'function handleSymbol(symbol) {
    switch (symbol) {
        case "AC":
            buffer = "0";
            break;
        case '=':
            if (previousOperator === null) {
                return;
            }
            flushOperation(parseInt(buffer));
            previousOperator = null;
            buffer = String(runningTotal);
            runningTotal = 0;
            break;
        case "Del":
            if (buffer.length === 1) {
                buffer = '0';
            } else {
                buffer = buffer.substring(0, buffer.length - 1);
       }
            break;
        case '+':
        case '-':
        case '/':
        case 'x':
            handleMath(symbol);
            break;
    }
}'

* AC: clear the calc by resetting the buffer to "0".
* = : computes the result using the last operator, updates the buffer, or resets the running total.
* Del: deletes the last digit from the buffer.
* (+, -, x, /):  calls func handleMath to initiate the mathematical operation.

------handleMath--------

'function handleMath(value) {
    if (buffer === "0") {
        return;
    }
    const intBuffer = parseInt(buffer);
    if (runningTotal === 0) {
        runningTotal = intBuffer;
    } else {
        flushOperation(intBuffer);
    }
    previousOperator = value;
    buffer = "0";
}' 

* If the buffer is not zero, it converts the buffer to an integer by using parseInt.
* It updates the running total based on the previous operator and current buffer.
* Sets the previousOperator to the clicked operator and resets the buffer.

-----flushOperation-------

'function flushOperation(intBuffer) {
    if (previousOperator === '+') {
        runningTotal += intBuffer;
    } else if (previousOperator === '-') {
        runningTotal -= intBuffer;
    } else if (previousOperator === 'x') {
        runningTotal *= intBuffer;
    } else {
        runningTotal /= intBuffer;
    }
}'
Checks the value of the previousOperator:
* If it's '+', it adds the intBuffer to the runningTotal.
* If it's '-, it subtracts the intBuffer from the runningTotal.
* If it's 'x', it multiplies the runningTotal by the intBuffer.
* If it's /, it divides the runningTotal by the intBuffer.

-------rerender-------

'function rerender() {
    screen.innerText = buffer;
}'

The func rerender calls, the display would show the current buffer. Like if I press the button number 1, the buffer would update to number 1, then call the func rerender, and it sets the screen.innerText to number 1. 

-------------init---------

'function init() {
    document.querySelector('.calc-buttons').addEventListener("click", function(event) {
        buttonClick(event.target.innerText);
    });
}

init();'

When a button inside this element is clicked, the func buttonClick is called with the inner text of the clicked button as an argument.
The func init is called to set up the event listener when the script is loaded. This allows the calculator to respond to button clicks and perform calculations. 

# ## ### Homework 3 ### ## # 


