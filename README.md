# 📡 Java RMI Square & Square Root Calculator
A simple Java Remote Method Invocation (RMI) application that demonstrates the fundamentals of distributed computing using JRMP (Java Remote Method Protocol). This project is designed to calculate the square and square root of a number entered by the client, while the logic resides on a remote server.

## 🚀 Features
Java RMI-based client-server communication.

Calculates:

✅ Square of a number

✅ Square Root of a number

Clean CLI-based interface for user interaction.

Demonstrates core concepts of:

1. Remote Interface

2. RMI Registry

3. Remote Method Invocation

4. Exception Handling


## 📁 Project Structure
```plaintext
RMI_Project/
└── src/
    └── Rmi/
        ├── Remote_Interface.java     # Defines remote methods
        ├── RMI_Client.java           # RMI client with menu interface
        └── RMI_Server.java           # Remote service logic + binding to registry
```

## 🧠 Concepts Demonstrated
Remote Interface: Interface extending Remote, defines methods callable by client

Remote Server: Implements interface and logic, registers with RMI Registry

Client: Looks up server, calls remote methods via stub

JRMP: Java Remote Method Protocol used for communication

RMI Registry: Stores references to remote services accessible by clients

## 🖼️ Sample Output

```markdown
****************************************
The RMI App for Squared and Squared_Root
****************************************

What do you want to do?
1 - Get the Square of the Number
2 - Get the Squared Root of the Number
Any other number to stop the process.

Enter choice
1
Enter a number:
9
81.0
```
## 📚 References
Head First Java by Kathy Sierra & Bert Bates

Java RMI Guide (Oracle)
