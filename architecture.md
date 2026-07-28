# Architecture

This Node.js CLI calculator is designed with a minimalist architecture, separating argument parsing and output handling from the core arithmetic logic. It leverages Node.js's built-in capabilities for command-line argument processing and standard JavaScript for calculations, requiring no external dependencies. The design emphasizes clear module separation for maintainability, while incorporating basic error handling for a robust user experience.

## Project
node-arithmetic-cli — A minimalist command-line interface calculator built with Node.js, capable of performing basic arithmetic operations directly from terminal arguments.

## Tech Stack
- Node.js: The JavaScript runtime environment for executing the CLI application.
- JavaScript: The primary programming language for implementing all application logic.

## Components
- CLI Entry Point (src/index.js): Handles command-line argument parsing, basic validation, dispatches operations to the calculator module, and formats the output to the user.
- Arithmetic Logic Module (src/calculator.js): Contains pure functions for performing addition, subtraction, multiplication, and division based on provided numeric operands.
- Argument Validation & Error Handling: Integrated within the CLI Entry Point, responsible for checking the number and type of arguments, ensuring valid numbers and supported operators, and providing informative error messages.

## Data Flow
Upon execution, the Node.js CLI entry point (src/index.js) reads command-line arguments (operator and two operands). It performs initial validation, ensuring the correct number of arguments and that operands are numeric. If validation fails, an error message is displayed, and the program exits. If valid, the entry point calls the appropriate arithmetic function within the calculator module (src/calculator.js) based on the provided operator. The calculator module computes the result, which is then returned to the entry point. Finally, the entry point formats and prints the calculation result to the standard output.

## Dependencies

