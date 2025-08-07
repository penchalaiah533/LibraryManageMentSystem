# 📚 Library Management System

## 🎯 Objective
A simple Java-based console application to manage books and users in a library. Built using **Object-Oriented Programming (OOP)** principles.

## 💻 Tools Used
- Java
- Visual Studio Code (VS Code)
- Git & GitHub
- Terminal (Command Line)

## 📂 Project Structure
```
LibraryManageMentSystem/
├── Book.java
├── User.java
├── Library.java
└── Main.java
```

## 🧠 OOP Concepts Demonstrated
- **Classes & Objects**: `Book`, `User`, and `Library` mirror real-world entities  
- **Encapsulation**: Private fields with public getters and methods  
- **Modularity & Abstraction**: System behavior split across classes for clean design  

## ✔️ Features
- Add books to the library  
- View all books with issue status  
- Issue and return books by book ID  
- Manage basic user interaction via CLI  

## ⚙️ How It Works
- Books are stored within the `Library` class in a collection  
- Method `issueBook(int id)` marks a book as issued if available  
- Method `returnBook(int id)` makes a previously issued book available again  

## 🚀 Run Instructions
Open the project folder in **VS Code**, then in the terminal:  
```bash
javac *.java
java Main
```

## ✅ Sample Interaction
```text
Library Menu:
1. Show Books
2. Issue Book
3. Return Book
4. Exit
Enter choice: 1

Available Books:
ID: 1, Title: Java Programming, Issued: false
ID: 2, Title: Python Basics, Issued: false

Enter choice: 2
Enter Book ID to issue: 2
Book issued: Python Basics
```

## 🙋‍♂️ Author
- **Penchal Narasimha**
- GitHub: [penchalaiah533](https://github.com/penchalaiah533)

## 🏁 Learning Outcome
By building and running this project, you gain practical experience in:
- Structuring multi-class Java applications
- Applying OOP principles effectively
- Using Git / GitHub for version control
