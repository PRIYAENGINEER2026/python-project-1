Interactive Personal Data Collector 🧑‍💻
📌 Project Description

The Interactive Personal Data Collector is a simple Python program that collects basic personal information from users through interactive input prompts.

It asks the user to enter their name, age, height, favourite number, and birth year. It then displays the collected information along with the data types and memory addresses of the variables.

This project is designed to practise basic Python programming concepts such as user input, variables, data types, type conversion, and the id() function.

🚀 Features
Collects the user's name.
Collects the user's age.
Collects the user's height in meters.
Collects the user's favourite number.
Displays all collected information.
Identifies the data type of each variable using type().
Displays the memory address of each variable using id().
Calculates an approximate age based on the birth year.
Displays a thank-you message before exiting.
🛠️ Technologies Used
Programming Language: Python 3
Concepts Used:
input() – To collect user information.
print() – To display output.
int() – To convert input into integers.
float() – To convert input into decimal numbers.
type() – To identify variable data types.
id() – To retrieve the identity of Python objects.
Arithmetic operations – To calculate approximate age.
📂 Project Structure
text
Interactive-Personal-Data-Collector/
│
├── personal_data_collector.py
└── README.md

▶️ How to Run the Project
Make sure Python 3 is installed on your computer.
Download or clone this repository.
Open the project folder in your code editor or terminal.
Run the following command:
bash
python personal_data_collector.py

Enter the requested information when prompted.
View your collected information and its details in the terminal.
💻 Sample Output
text
welcome to the interactive personal data collector!

please enter your name: Rahul
please enter your age: 20
please enter your height in meters: 1.75
please enter your favourite number: 7

Rahul
20
1.75
7

thank you! here is the information we collected:

Type: <class 'str'> , Memory Address: ...
Type: <class 'int'> , Memory Address: ...
Type: <class 'float'> , Memory Address: ...
Type: <class 'int'> , Memory Address: ...

your birth year is approximately: 2006
2006
(based on your age of 20 )

thank you for using the personal data collector. Goodbye!


Note: Memory addresses may differ each time the program runs. The sample output is illustrative.

📚 Learning Objectives

By completing this project, you can understand:

How to take input from users in Python.
How to store information in variables.
The difference between strings, integers, and floating-point numbers.
How to perform type conversion.
How to use Python's built-in type() and id() functions.
How to perform basic mathematical calculations.
How to display formatted output using print().
🔮 Future Improvements
Add input validation to prevent invalid entries.
Calculate the user's exact age using the current date.
Display the collected information in a more organised format.
Save collected information to a file.
Add exception handling for incorrect inputs.
👨‍💻 Author

Created as a beginner-friendly Python programming project to practise fundamental Python concepts.

📜 License

This project is open-source and available for educational and learning purposes.