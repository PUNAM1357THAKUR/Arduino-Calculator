# Arduino-Calculator
This project is an Arduino-based calculator that uses a 4x4 keypad for input and a 16x2 LCD screen for displaying the numbers, operations, and results. It is designed to perform basic arithmetic calculations.

# Features
Basic Arithmetic: Performs addition (+), subtraction (-), multiplication (*), and division (/).
Real-time Display: Shows the current number, operator, and second number as you type.
Clear Function: The . key acts as a reset button to clear the LCD and calculation.
Hardware-based: The logic is implemented directly on the microcontroller without relying on external libraries.

# Components
The following components are required to build this project:

Arduino Mega (or a compatible Arduino board)
16x2 LCD display
4x4 Matrix Keypad

# Working
The program works by continuously scanning the keypad for a key press.
Keypad Scanning: The getkey() function iterates through rows and columns to detect which key is pressed.
Input Handling: The calc() function processes the key presses. It builds up the first number (num1), waits for an operator (op), and then builds the second number (num2).
Calculation: When the = key is pressed, a switch statement performs the arithmetic operation.
Display: The write_string() and set_cursor() functions are used to update the LCD display in real-time, showing the current state of the calculation.

# Wokwi Simulation
You can test and run this project in a web browser using the Wokwi online simulator. The simulation includes the exact code and circuit diagram, allowing you to experiment without any physical hardware.

Link to Wokwi Project: [https://wokwi.com/projects/439380352050787329]
