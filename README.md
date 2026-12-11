# 🔐 Password Strength Checker

## Project Overview

The **Password Strength Checker** is a simple Python-based cybersecurity tool designed to evaluate the strength of user passwords based on predefined security criteria.

The program analyzes a password against five fundamental requirements and classifies its strength as **Weak, Medium, or Strong** based on the total number of criteria satisfied.

This project demonstrates foundational Python programming skills and introduces basic cybersecurity concepts related to password security and authentication.

## 🎯 Project Objectives

- Understand the importance of strong passwords in cybersecurity.
- Implement password validation using Python.
- Apply conditional statements and loops to evaluate password characteristics.
- Use Python's built-in `string` module.
- Develop a basic security assessment tool.

## ⚙️ Features

The password checker evaluates passwords using the following criteria:

| Criteria | Description | Score |
|---|---|---|
| Minimum Length | Password must contain at least 8 characters. | +1 |
| Uppercase Letters | Contains at least one uppercase letter (A–Z). | +1 |
| Lowercase Letters | Contains at least one lowercase letter (a–z). | +1 |
| Numbers | Contains at least one numeric digit (0–9). | +1 |
| Special Characters | Contains at least one special character. | +1 |

### Password Strength Classification

The program assigns a strength level based on the total score:

| Score | Password Strength |
|---|---|
| 0–2 | Weak |
| 3–4 | Medium |
| 5 | Strong |

## 🛠️ Technologies Used

- **Programming Language:** Python 3
- **Python Module:** `string`
- **Concepts:** Functions, conditional statements, loops, string manipulation, and list iteration.

## 🚀 Getting Started

### Prerequisites

Ensure that Python 3 is installed on your computer.

You can verify your installation by running:

```bash
python --version
```

### Installation

1. Clone this repository:

```bash
git clone https://github.com/mmesopascale/cybersecurityprojectportfolio.git
```

2. Navigate to the project directory:

```bash
cd cybersecurityprojectportfolio
```

3. Run the password checker:

```bash
python passwordchecker.py
```

4. Enter a password when prompted to receive its strength assessment.

## 💻 Usage Example

**Example 1: Weak Password**

```text
===PASSWORD STRENGTH CHECKER===
Enter password: hello
Password strength: weak
```

**Example 2: Medium Password**

```text
===PASSWORD STRENGTH CHECKER===
Enter password: Hello123
Password strength: medium
```

**Example 3: Strong Password**

```text
===PASSWORD STRENGTH CHECKER===
Enter password: Hello123@
Password strength: strong
```

## 🔍 How It Works

The program uses a function called `check_password()` to evaluate the password.

It performs the following operations:

1. Initializes a score variable at zero.
2. Checks whether the password meets the minimum length requirement.
3. Checks for uppercase and lowercase characters.
4. Checks for numeric digits.
5. Checks for special characters using Python's `string.punctuation` module.
6. Assigns one point for each satisfied condition.
7. Returns a password strength classification based on the final score.

## 📚 Key Learning Outcomes

Through this project, I gained practical experience in:

- Writing reusable Python functions.
- Applying logical conditions to password validation.
- Understanding basic password security requirements.
- Using Python modules to simplify string operations.
- Developing a command-line cybersecurity application.

## ⚠️ Security Disclaimer

This project is an educational demonstration of basic password strength assessment.

It does not evaluate password entropy, detect compromised passwords, assess password reuse, or protect against brute-force and dictionary attacks.

A password classified as strong by this tool is not necessarily secure against modern attack techniques.

**Important:** Do not enter real or sensitive passwords into this educational application.

## 🔮 Future Improvements

Potential enhancements include:

- Implementing password entropy calculations.
- Detecting commonly used or easily guessed passwords.
- Integrating a compromised-password checking service.
- Adding a graphical user interface (GUI).
- Providing recommendations for improving weak passwords.

## 👩‍💻 Author

**Mmeso Pascale Ezeokoli**

Aspiring Cybersecurity Professional | Python Learner

GitHub: [@mmesopascale](https://github.com/mmesopascale)

## 📄 License

This project is available for educational and learning purposes. You are welcome to explore, learn from, and build upon it.

---

*Part of my Cybersecurity Project Portfolio — documenting my journey in developing practical cybersecurity and programming skills.*
