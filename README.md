# Interactive Personal Data Collector 🧑‍💻

## 📌 Project Description

The **Interactive Personal Data Collector** is a simple Python program
that collects basic personal information from users through interactive
input prompts.

It asks the user to enter their name, age, height in meters, and
favourite number. It then displays the collected information along with
the data type and memory address of each variable. The program also
calculates an approximate birth year based on the user's age.

This project is designed to practise basic Python programming concepts
such as user input, variables, data types, type conversion, the `type()`
function, and the `id()` function.

## 🚀 Features

-   Collects the user's name.
-   Collects the user's age.
-   Collects the user's height in meters.
-   Collects the user's favourite number.
-   Displays all collected information.
-   Identifies the data type of each variable using `type()`.
-   Displays the identity (memory address representation) of each object
    using `id()`.
-   Calculates an approximate birth year based on the user's age.
-   Displays a thank-you message before exiting.

## 🛠️ Technologies Used

**Programming Language:** Python 3

**Concepts Used:** - `input()` -- To collect user information. -
`print()` -- To display output. - `int()` -- To convert input into
integers. - `float()` -- To convert input into decimal numbers. -
`type()` -- To identify variable data types. - `id()` -- To retrieve the
identity of Python objects. - Arithmetic operations -- To calculate the
approximate birth year.

## 📂 Project Structure

``` text
Interactive-Personal-Data-Collector/
│
├── personal_data_collector.py
├── output.png
└── README.md
```

## ▶️ How to Run the Project

1.  Make sure Python 3 is installed on your computer.
2.  Download or clone this repository.
3.  Open the project folder in your code editor or terminal.
4.  Run the following command:

``` bash
python personal_data_collector.py
```

5.  Enter the requested information when prompted.
6.  View the collected information and its details in the terminal.

## 💻 Program Output

The following screenshot shows an example run of the program:

![Program output](output.png)

In this example, the program collects the name **Alice**, age **25**,
height **1.68** meters, and favourite number **7**. It displays each
value with its data type and object identity, then estimates the birth
year as **2001**.

**Note:** The displayed object identity values may differ each time the
program runs. The calculated birth year is approximate because it is
based only on age, not the user's exact date of birth.

## 📚 Learning Objectives

By completing this project, you can understand:

-   How to take input from users in Python.
-   How to store information in variables.
-   The difference between strings, integers, and floating-point
    numbers.
-   How to perform type conversion.
-   How to use Python's built-in `type()` and `id()` functions.
-   How to perform basic mathematical calculations.
-   How to display formatted output using `print()`.

## 🔮 Future Improvements

-   Add input validation to prevent invalid entries.
-   Calculate the user's exact age using the current date and date of
    birth.
-   Display the collected information in a more organised format.
-   Save collected information to a file.
-   Add exception handling for incorrect inputs.

## 👨‍💻 Author

Created as a beginner-friendly Python programming project to practise
fundamental Python concepts.

## 📜 License

This project is open-source and available for educational and learning
purposes.
