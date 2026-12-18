# 🔐 Password Strength Checker

A Python application that evaluates the strength of a password based on multiple security requirements.

## Project Preview

![Password Strength Checker Preview](./Password_Checker.jpg)

## Features

- Checks for a minimum length of 8 characters
- Verifies uppercase letters
- Verifies lowercase letters
- Verifies numbers
- Verifies special characters
- Detects spaces
- Detects common passwords
- Detects repeated characters
- Generates a password strength score
- Displays a visual strength bar

## Password Classification

- 🔴 Weak Password
- 🟡 Moderate Password
- 🟢 Strong Password
- 🔵 Very Strong Password

## Technologies Used

- Python 3
- Regular Expressions (`re` module)

## How to Run

1. Clone the repository:

```bash
git clone [https://github.com/ElmerCIBS/python-security-and-cli-projects.git](https://github.com/ElmerCIBS/python-security-and-cli-projects.git)
```

2. Navigate to the project folder:

```bash
cd "python-security-and-cli-projects/Password Strength Checker"
```

3. Run the program:

```bash
python3 Password_checker.py
```

## Example Output

```text
================================
      PASSWORD CHECKER
================================

Password Requirements:
- At least 8 characters
- One uppercase letter
- One lowercase letter
- One number
- One special character
- No spaces

--- PASSWORD STRENGTH RESULT ---
Strength: [████████]
Password Strength Score: 8/8
Requirements Met: 8/8

🔵 Very Strong Password

Excellent! Your password meets all security requirements.
```

## Project Structure

```text
Password Strength Checker/
│
├── Password_checker.py
├── Password_Checker.jpg
└── README.md
```

## Skills Demonstrated

- Input validation
- Regular expressions (`re`)
- Conditional statements
- String manipulation
- Cybersecurity fundamentals
- Python programming

## Author

**Elmer Chavarría**

IT Support | Junior Cybersecurity Analyst | SOC / NOC

- GitHub: [@ElmerCIBS](https://github.com/ElmerCIBS)
- LinkedIn: [Elmer Chavarría](https://www.linkedin.com/in/elmerchavarria/)

---

*This project was created as part of my Python programming and cybersecurity portfolio.*
