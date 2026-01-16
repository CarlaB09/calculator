# Simple Web Calculator

A clean, functional web-based calculator built using a "Logic-First" approach. This project
features a high-contrast UI and a responsive grid layout, designed to handle basic arithmetic
operations with ease.

[Page link](https://carlab09.github.io/calculator/)

## 🛠️ Tech Stack
*  HTML5: Structured using semantic elements and a button-based grid.
*  CSS3: Utilizes CSS Grid for the button layout and custom styling for the 3D button effect.
*  JavaScript (ES6): Handles the calculation logic, event listeners, and display updates.


## Features
* Core Arithmetic: Supports addition, subtraction, multiplication, and division.
* Clear Functionality: Includes an "AC" (All Clear) button to reset the calculation state.
* Visual Feedback: High-contrast buttons (Red for clear, Blue for equals) to improve user navigation.
* Responsive Input: Designed to work via mouse clicks or touch-screen interactions.

## 💡 How It Works
The calculator operates using a simple event-driven architecture:
* Event Listeners: JavaScript listens for clicks on the buttons.
* State Management: The app tracks the currentValue, previousValue, and the chosen operator.
* The Calculation: When the = button is pressed, the string or stored values are processed using a function (or eval() for simple logic) to update the screen.
