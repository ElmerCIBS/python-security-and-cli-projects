# Python Roulette – Random Number Generator

A simple interactive roulette simulator built with Python. This project generates random numbers between 0 and 99 and includes a second mode that allows users to generate random multiples of a selected number.

The application runs directly in the Python console and features ASCII art, input validation, spin history, and a session summary.

## Project Preview

### 1. Application Start

![Python Roulette - Start Screen](./01-project-start.png)

### 2. Normal Roulette

![Python Roulette - Normal Mode](./02-normal-roulette.png)

### 3. Multiples Roulette – Example: Multiples of 5

![Python Roulette - Multiples of 5](./03-multiples-roulette.png)

### 4. Session Summary and Exit

![Python Roulette - Session End](./04-session-exit.png)

## Features

- **Normal Roulette:** Generates a random integer between 0 and 99.
- **Multiples Roulette:** Generates a random multiple of a user-selected number.
- **ASCII Art Interface:** Custom terminal-style graphics for the title, winning numbers, and exit screen.
- **Input Validation:** Handles invalid menu selections and incorrect numerical inputs.
- **Spin History:** Keeps track of all generated numbers during the session.
- **Session Summary:** Displays the total number of spins and all generated results.
- **Exit Command:** Type `exit` to finish the application.

## Technologies Used

- Python 3
- Random module
- Functions
- Loops and conditional statements
- Lists and dictionaries
- Exception handling
- User input validation
- ASCII Art

## How to Run

### Requirements

- Python 3.x installed on your computer.

### Steps

1. Clone the repository:

   ```bash
   git clone [https://github.com/ElmerCIBS/Python-Roulette.git](https://github.com/ElmerCIBS/Python-Roulette.git)
   ```

2. Navigate to the project directory:

   ```bash
   cd Python-Roulette
   ```

3. Run the Python script:

   ```bash
   python3 roulette.py
   ```

You can also open the script using Python IDLE and select **Run > Run Module**.

## How to Use

When the application starts, select one of the available modes:

| Option | Mode | Description |
| :--- | :--- | :--- |
| 1 | Normal Roulette | Generates a random number from 0 to 99. |
| 2 | Multiples Roulette | Generates a random multiple of your selected number. |

### Normal Roulette

Select option `1` and press ENTER to generate a random number.

### Multiples Roulette

Select option `2` and enter a number between 1 and 99.

For example, entering `5` generates a random multiple of 5 between 0 and 99.

Possible results include:

`0, 5, 10, 15, 20, 25, 30 ... 95`

### Exit the Application

Type `exit` and press ENTER to close the program and display the session summary.

## Project Structure

```text
Python-Roulette/
│
├── roulette.py
├── README.md
├── 01-project-start.png
├── 02-normal-roulette.png
├── 03-multiples-roulette.png
└── 04-session-exit.png
```

## What I Learned

Through this project, I practiced and strengthened my understanding of:

- Using Python's `random` module to generate random values.
- Organizing code into reusable functions.
- Working with lists and dictionaries.
- Implementing loops and conditional logic.
- Handling invalid user input with `try` and `except`.
- Building interactive console applications.
- Displaying formatted output using ASCII art.

## Future Improvements

Some ideas for future versions:

- Add a graphical user interface (GUI).
- Implement configurable number ranges.
- Add statistics and frequency analysis.
- Save session history to a file.
- Add automated unit tests.

## Author

**Elmer Chavarría**

IT Support | Junior Cybersecurity Analyst | SOC / NOC

- GitHub: [@ElmerCIBS](https://github.com/ElmerCIBS)
- LinkedIn: [Elmer Chavarría](https://www.linkedin.com/in/elmerchavarria/)

---

*Built as a hands-on Python learning project.*
