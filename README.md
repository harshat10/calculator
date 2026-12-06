# Ex04 Simple Calculator - React Project
## Date:27-11-2026
## Name : HARSHAT G
## Reg No : 212224040106

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
#### App.jsx
```
import { useState } from "react";
import "./App.css";

function App() {
  const [a, setA] = useState("");
  const [b, setB] = useState("");
  const [result, setResult] = useState("");

  return (
    <div className="calculator">
      <h1>Simple Calculator</h1>

      <input type="number" placeholder="First Number"
        onChange={e => setA(e.target.value)} />

      <input type="number" placeholder="Second Number"
        onChange={e => setB(e.target.value)} />

      <div>
        <button onClick={() => setResult(Number(a)+Number(b))}>+</button>
        <button onClick={() => setResult(a-b)}>-</button>
        <button onClick={() => setResult(a*b)}>*</button>
        <button onClick={() => setResult(Number(b) === 0 ? "Cannot divide by zero" : a/b)}>/</button>
      </div>

      <h2>Result: {result}</h2>
    </div>
  );
}

export default App;
```

App.css
```
body {
    background: lightblue;
    font-family: Arial;
    text-align: center;
}

.calculator {
    margin: 50px auto;
    padding: 20px;
    background: rgb(255, 3, 3);
    width: 300px;
    border-radius: 10px;
}

input {
    padding: 10px;
    margin: 10px;
}

button {
    padding: 10px 20px;
    margin: 5px;
    background: black;
    color: white;
    border: none;
    cursor: pointer;
}
.calculator h1 {
    font-size: 26px;
    white-space: nowrap;
}
```

## OUTPUT

![alt text](1.png)

![alt text](add.png)

![alt text](sub.png)

![alt text](mult.png)

![alt text](div.png)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
