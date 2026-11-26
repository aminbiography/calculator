# Scientific Calculator – Online Mathematical Calculator

A browser-based **Scientific Calculator** built with HTML5, CSS3, and JavaScript. The application provides basic arithmetic operations and scientific functions, including square root, logarithms, trigonometric calculations, exponential functions, and power operations.

The calculator combines a straightforward interface with JavaScript functions for input handling, operation selection, mathematical computation, and result display.

## Live Demo

[Open Scientific Calculator](https://aminbiography.github.io/calculator/)

## Project Overview

The Scientific Calculator is a front-end web application designed to perform everyday arithmetic and selected scientific calculations directly in a web browser.

The interface includes a numerical keypad, arithmetic operators, a calculation display, and scientific function buttons. Its JavaScript logic manages operands, selected operations, calculation execution, and display updates.

## Project Objective

The objective of this project is to develop a functional browser-based calculator while exploring mathematical operations, JavaScript logical functions, conditional statements, event handling, and dynamic user interface updates.

## Features

- **Basic Arithmetic:** Addition, subtraction, multiplication, and division.
- **Scientific Calculations:** Square root, logarithms, trigonometric functions, and exponential calculations.
- **Power Operation:** Calculate powers using the exponent operator.
- **Numerical Input:** Enter numbers and decimal values through the calculator keypad.
- **Calculation Display:** Show mathematical expressions and their calculated results.
- **Clear Function:** Reset the display and calculator state.
- **Automatic Operation Handling:** Calculate an existing operation when another operator is selected after entering the second operand.
- **Responsive Interface:** CSS media queries adapt the calculator layout for smaller screens.
- **Interactive Buttons:** Perform calculations through JavaScript event handlers.

## Logical Functions

Logical functions are the core JavaScript functions responsible for managing calculator input, maintaining its calculation state, selecting mathematical operations, and displaying results.

Rather than treating the calculator as a collection of buttons, its implementation uses separate functions to control the calculation process.

### 1. `appendNumber(number)`

**Purpose:** Adds a numerical digit or decimal point to the calculator input.

**Logical process:**
- Checks whether the user is entering the first or second operand.
- Appends the input to the corresponding operand variable.
- Updates the calculator display.

```javascript
function appendNumber(number) {
    if (isSecondOperand) {
        secondOperand += number;
    } else {
        firstOperand += number;
    }

    display.value += number;
}
```

### 2. `setOperation(operation)`

**Purpose:** Selects the mathematical operator for a calculation.

**Logical process:**
- Checks whether an operation is already selected.
- If the second operand has been entered, calculates the pending operation first.
- Stores the newly selected operator.
- Updates the display and changes the operand-entry state.

```javascript
function setOperation(operation) {
    if (currentOperation && isSecondOperand) {
        calculateResult();
    }

    currentOperation = operation;
    display.value += operation;
    isSecondOperand = true;
}
```

### 3. `calculateResult()`

**Purpose:** Performs the selected arithmetic calculation.

**Logical process:**
- Checks whether an operator and both operands are available.
- Combines the operands and operator into an expression.
- Evaluates the expression using JavaScript `eval()`.
- Displays the expression and result.
- Stores the result as the next first operand.
- Resets the second operand and operation state.

```javascript
function calculateResult() {
    if (currentOperation && isSecondOperand && secondOperand) {
        const expression = firstOperand + currentOperation + secondOperand;

        const result = eval(expression);
        display.value = `${expression}=${result}`;

        firstOperand = result.toString();
        secondOperand = '';
        currentOperation = null;
        isSecondOperand = false;
    }
}
```

### 4. `calculateFunction(func)`

**Purpose:** Executes a selected scientific mathematical function.

**Logical process:**
- Reads the current display value.
- Converts the input into a floating-point number.
- Uses a `switch` statement to identify the selected function.
- Executes the corresponding JavaScript `Math` method.
- Displays the function and its result.
- Updates the calculator's internal state.

```javascript
function calculateFunction(func) {
    let value = parseFloat(display.value);
    let result;

    switch (func) {
        case 'sqrt':
            result = Math.sqrt(value);
            break;

        case 'log':
            result = Math.log10(value);
            break;

        case 'ln':
            result = Math.log(value);
            break;

        case 'sin':
            result = Math.sin(value);
            break;

        case 'cos':
            result = Math.cos(value);
            break;

        case 'tan':
            result = Math.tan(value);
            break;

        case 'exp':
            result = Math.exp(value);
            break;

        default:
            result = value;
    }

    display.value = `${func}(${value})=${result}`;

    firstOperand = result.toString();
    secondOperand = '';
    currentOperation = null;
    isSecondOperand = false;
}
```

### 5. `clearDisplay()`

**Purpose:** Clears the calculator and resets its internal variables.

**Logical process:**
- Clears the displayed expression.
- Resets the first operand.
- Resets the second operand.
- Removes the selected operation.
- Returns the calculator to its initial input state.

```javascript
function clearDisplay() {
    display.value = '';

    firstOperand = '';
    secondOperand = '';
    currentOperation = null;
    isSecondOperand = false;
}
```

### Calculator State Variables

The calculator uses JavaScript variables to manage the current calculation.

| Variable | Responsibility |
|---|---|
| `display` | References the calculator's display element |
| `currentOperation` | Stores the selected arithmetic operator |
| `firstOperand` | Stores the first numerical input |
| `secondOperand` | Stores the second numerical input |
| `isSecondOperand` | Determines which operand receives the next input |

### Logical Flow

The calculator follows this general execution sequence:

1. **Input:** The user enters numerical values.
2. **Operand Management:** The application stores the first and second operands.
3. **Operation Selection:** The user selects an arithmetic operator.
4. **Calculation:** The application executes the selected operation.
5. **Result Display:** The calculated result appears on the display.
6. **State Reset:** The result becomes available as the next first operand, or the user can clear the calculator.

## Mathematical Functions

The calculator uses JavaScript's built-in `Math` object to perform scientific calculations.

| Function | Mathematical Operation | JavaScript Method |
|---|---|---|
| `+` | Addition | Arithmetic operator |
| `-` | Subtraction | Arithmetic operator |
| `*` | Multiplication | Arithmetic operator |
| `/` | Division | Arithmetic operator |
| `xʸ` | Exponentiation | `**` operator |
| `√` | Square root | `Math.sqrt()` |
| `log` | Base-10 logarithm | `Math.log10()` |
| `ln` | Natural logarithm | `Math.log()` |
| `sin` | Sine | `Math.sin()` |
| `cos` | Cosine | `Math.cos()` |
| `tan` | Tangent | `Math.tan()` |
| `eˣ` | Exponential function | `Math.exp()` |

**Note:** JavaScript trigonometric functions interpret input angles in radians, not degrees.

## Technologies Used

- **HTML5:** Structures the calculator interface and input elements.
- **CSS3:** Provides styling, layout, calculator grid, and responsive design.
- **JavaScript:** Controls calculator operations, logical functions, and mathematical computations.
- **JavaScript Math Object:** Provides built-in scientific mathematical functions.
- **CSS Grid:** Organizes numerical and operation buttons.

## Project Structure

```text
calculator/
│
├── index.html    # HTML structure, embedded CSS, and JavaScript
└── README.md     # Project documentation
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/aminbiography/calculator.git
```

### 2. Navigate to the Project Directory

```bash
cd calculator
```

### 3. Run the Application

Open `index.html` in your preferred web browser.

No additional package installation or build process is required.

## Responsive Design

The calculator uses CSS media queries to adjust its layout for smaller screens.

- The main calculator layout uses a four-column CSS Grid.
- At viewport widths below 600px, the container and button dimensions are adjusted.
- At viewport widths below 400px, the calculator changes to a two-column layout.

## Project Limitations

- The calculator uses JavaScript `eval()` to evaluate arithmetic expressions.
- Trigonometric calculations use radians.
- The implementation does not include dedicated division-by-zero error handling.
- Input validation and advanced mathematical expression parsing are not implemented.
- The application does not include calculation history or persistent storage.
- The scientific functions operate on the current display value.

## Potential Enhancements

- Replace `eval()` with a safer mathematical expression parser.
- Add degree and radian selection.
- Implement additional scientific operations.
- Introduce input validation and error handling.
- Add keyboard-based calculator controls.
- Include calculation history.
- Improve accessibility and interface responsiveness.
- Add additional mathematical constants such as π and e.

## Author

**Mohammad Aminul Islam**

GitHub: [aminbiography](https://github.com/aminbiography/)

## License

This project is licensed under the MIT License.

Copyright (c) 2026 Mohammad Aminul Islam

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

#ScientificCalculator #OnlineCalculator #JavaScriptCalculator #Calculator #MathematicalFunctions #LogicalFunctions #JavaScriptLogic #JavaScriptFunctions #ArithmeticOperations #ScientificComputing #BasicMathematics #AdvancedMathematics #SquareRoot #Logarithm #NaturalLogarithm #Trigonometry #Sine #Cosine #Tangent #ExponentialFunction #PowerFunction #HTML5 #CSS3 #JavaScript #DOMManipulation #ConditionalStatements #SwitchStatement #EventHandling #ResponsiveWebDesign #FrontendDevelopment #WebDevelopment #MohammadAminulIslam

---

