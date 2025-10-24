# Bank Project - OOP Version (C++)
*Developed by Mohammed Salah Salih*

---

![Language](https://img.shields.io/badge/Language-C++-blue.svg)
![Paradigm](https://img.shields.io/badge/Paradigm-OOP-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)
![Platform](https://img.shields.io/badge/Platform-Console-lightgrey.svg)

---

## Table of Contents
1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Core Classes](#core-classes)
4. [Learning Context](#learning-context)
5. [How to Run](#how-to-run)

---


## Overview
This is the **OOP version** of the Bank Management System built in **C++**. 
By applying **object-oriented programming** the project is more organized, flexible, and easier to extend with new functionalities compared to the [Procedural version](https://github.com/MohammedSalahCode/BankProject_Procedural).

---

## Key Features
- **Client Management:** Find, Add, Update, Delete, List clients  
- **User Management:** Manage users with permissions  
- **Transactions:** Deposit, Withdraw, Transfer, Calculate total balances, Transaction logs  
- **Security:** Login system, user permissions control, encrypted passwords, lock after failed attempts  
- **Currency Exchange:** Manage currencies and perform conversions  
- **Logging:** Track user logins and transactions  

---

##  Core Classes

| Class File        | Description                                 |
|-------------------|---------------------------------------------|
| `clsBankClient.h` | Handles client data and account operations  |
| `clsUser.h`       | Manages user information and access permissions |
| `clsCurrency.h`   | Represents and manages currency exchange data |
| `clsPerson.h`     | Base class containing shared person attributes |

---

##  Learning Context  
Developed as part of the **Full-Stack Roadmap** on [ProgrammingAdvices.com](https://programmingadvices.com),  
under the mentorship of **Mohammed Abu Hadhoud**.  

---

##  How to Run

1. **Compile** the project using your preferred C++ IDE or compiler.  
2. Run the program as a **Console Application**.  
3. All data is stored in **text files** in the project directory:  
   `Clients.txt`, `Users.txt`, `Currencies.txt`, `LoginRegister.txt`, `TransfersLog.txt`

---

> Note: Implements OOP concepts, security practices including permissions, UI screens, and system logging for a complete bank management system.