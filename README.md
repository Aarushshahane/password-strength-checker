# password-strength-checker
A Python-based tool to evaluate password strength using basic security checks.

# 🔐 Password Strength Checker

A simple Python project that evaluates password strength using basic security checks.

## Features
- Checks password length
- Detects uppercase and lowercase letters
- Checks numeric characters
- Detects special characters
- Generates a security score

## Technology
- Python 3

## How to Run

```bash
python password_checker.py
```

## Purpose
Created for learning Python programming and cybersecurity fundamentals.

## Author
Aarush Shahane


?variant="standard" id="58213" title="password_checker.py"}
import string
import getpass

def check_password(password):
    score = 0

    if len(password) >= 12:
        score += 1

    if any(c.isupper() for c in password):
        score += 1

    if any(c.islower() for c in password):
        score += 1

    if any(c.isdigit() for c in password):
        score += 1

    if any(c in string.punctuation for c in password):
        score += 1

    print("\n--- PASSWORD SECURITY REPORT ---")

    if score <= 2:
        print("Strength: Weak")
    elif score <= 4:
        print("Strength: Medium")
    else:
        print("Strength: Strong")

    print(f"Security Score: {score}/5")


print("================================")
print("     PASSWORD STRENGTH CHECKER")
print("================================")

password = getpass.getpass("Enter your password: ")

check_password(password)
