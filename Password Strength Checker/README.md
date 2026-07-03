# 🔐 Password Strength Checker

A Python application that evaluates the strength of a password based on multiple security requirements.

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

1. Download or clone the repository:

```bash
git clone https://github.com/TU-USUARIO/password-strength-checker.git
```

2. Open the project folder:

```bash
cd password-strength-checker
```

3. Run the program:

```bash
python "PASSWORD CHECKER.py"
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

## Skills Demonstrated

- Input validation
- Regular expressions
- Conditional statements
- String manipulation
- Cybersecurity fundamentals
- Python programming

## Author

**Elmer Chavarría**

This project was created as part of my Python programming portfolio.

import re

print("================================")
print("      PASSWORD CHECKER")
print("================================")

print("\nPassword Requirements:")
print("- At least 8 characters")
print("- One uppercase letter")
print("- One lowercase letter")
print("- One number")
print("- One special character")
print("- No spaces")

password = input("\nEnter a password: ")

puntos = 0
errores = []

# Minimum length
if len(password) >= 8:
    puntos += 1
else:
    errores.append("Password must contain at least 8 characters")

# Uppercase letter
if re.search(r"[A-Z]", password):
    puntos += 1
else:
    errores.append("Password must contain at least one uppercase letter")

# Lowercase letter
if re.search(r"[a-z]", password):
    puntos += 1
else:
    errores.append("Password must contain at least one lowercase letter")

# Number
if re.search(r"\d", password):
    puntos += 1
else:
    errores.append("Password must contain at least one number")

# Special character
if re.search(r"[^A-Za-z0-9]", password):
    puntos += 1
else:
    errores.append("Password must contain at least one special character")

# No spaces
if " " not in password:
    puntos += 1
else:
    errores.append("Password must not contain spaces")

# Common passwords
common_passwords = ["123456", "password", "qwerty", "admin", "12345678"]

if password.lower() not in common_passwords:
    puntos += 1
else:
    errores.append("Password is too common and easy to guess")

# Repeated characters
if not re.search(r"(.)\1{3,}", password):
    puntos += 1
else:
    errores.append("Password must not contain the same character 4 times in a row")

# Strength bar
bar = "█" * puntos + "░" * (8 - puntos)

print("\n--- PASSWORD STRENGTH RESULT ---")
print(f"Strength: [{bar}]")
print(f"Password Strength Score: {puntos}/8")
print(f"Requirements Met: {puntos}/8")

# Classification
if puntos <= 3:
    print("🔴 Weak Password")
elif puntos <= 5:
    print("🟡 Moderate Password")
elif puntos <= 7:
    print("🟢 Strong Password")
else:
    print("🔵 Very Strong Password")
    print("Excellent! Your password meets all security requirements.")

# Recommendations
if errores:
    print("\nRecommendations:")
    for error in errores:
        print(f"- {error}")

