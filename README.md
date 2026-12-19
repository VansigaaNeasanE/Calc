# Ex.06 Design of a Standard Calculator
## Date:
06-12-2026
## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
index.html

{% load static %}

<html>
<head>
    <title>My Calculator</title>
    <link rel="stylesheet" href="{% static 'style.css' %}">
</head>

<body>

    <div class="calculator">

        <h2>Calculator</h2>

        <input type="text" id="display" readonly>

        <div class="buttons">
            <button onclick="clearDisplay()">C</button>
            <button onclick="addValue('/')">÷</button>
            <button onclick="addValue('*')">×</button>
            <button onclick="addValue('-')">-</button>

            <button onclick="addValue('7')">7</button>
            <button onclick="addValue('8')">8</button>
            <button onclick="addValue('9')">9</button>
            <button onclick="addValue('+')">+</button>

            <button onclick="addValue('4')">4</button>
            <button onclick="addValue('5')">5</button>
            <button onclick="addValue('6')">6</button>
            <button onclick="calculate()">=</button>
            

            <button onclick="addValue('1')">1</button>
            <button onclick="addValue('2')">2</button>
            <button onclick="addValue('3')">3</button>
            <button onclick="addValue('0')">0</button>
            
        </div>

    </div>

    <script>
        function addValue(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function calculate() {
            try {
                let result = Function("return " + document.getElementById("display").value)();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid calculation");
                }

                document.getElementById("display").value = result;
            }
            catch {
                document.getElementById("display").value = "Error";
            }
        }
    </script>

</body>
</html>

style.css


body {
    background-color: lavender;
    font-family: Arial;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.calculator {
    background-color: white;
    padding: 25px;
    border-radius: 20px;
    width: 260px;
    text-align: center;
    box-shadow: 0 5px 15px #c9b8ad;
}

h2 {
    color: #49332D;
}

#display {
    width: 90%;
    height: 45px;
    margin-bottom: 20px;
    border: 1px solid #D9B9AC;
    border-radius: 10px;
    font-size: 22px;
    text-align: right;
    padding: 5px;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
}

button {
    width: 50px;
    height: 50px;
    border: none;
    border-radius: 50%;
    background-color: #F5EDE7;
    color: #49332D;
    font-size: 18px;
    box-shadow: 0 3px 5px #c9b8ad;
    cursor: pointer;
}

button:hover {
    background-color: #D9B9AC;
}

button:active {
    box-shadow: none;
    transform: translateY(2px);
}

```
## OUTPUT:
webside:
![alt text](image.png)

server side:
![alt text](image-1.png)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
