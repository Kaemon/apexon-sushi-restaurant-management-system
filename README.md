# 🍣 ApexOn Sushi Management System

A multi-user restaurant management system for **ApexOn Sushi**, developed as a group project for the **Introduction to Object-Oriented Programming (IOOP)** module. Built with C# .NET Windows Forms and Microsoft SQL Server.

## 👥 User Roles

### 👤 Administrator
- Full CRUD for all user accounts (Manager, Chef, etc.)
- View customer feedback
- View sales reports (filter by month, category, chef)
- Update own profile

### 👔 Manager
- Full CRUD for menu items and categories (Sashimi, Nigiri, Sushi, etc.)
- Full CRUD for restaurant halls (capacity, party types)
- View reservation reports (filter by month and type)
- Update own profile

### 👨‍🍳 Chef
- View and update incoming order status (In Progress / Complete)
- Full CRUD for ingredient inventory
- Update own profile

### 📋 Reservation Coordinator
- Process new reservation requests
- Manage and update existing reservations
- View all pending and confirmed requests
- Update own profile

### 🧑‍💼 Customer
- Browse menu by category and place orders
- Submit dining feedback
- Make private dining room reservations
- Check reservation status
- Update own profile

## 🛠️ Tech Stack

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_WinForms-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white)

## 🚀 Getting Started

### Prerequisites
- Visual Studio 2019+
- .NET Framework
- Microsoft SQL Server

### Installation
1. Clone the repository
2. Open the `.sln` file in Visual Studio
3. Set up the SQL Server database using the provided SQL scripts
4. Update the connection string in the config file
5. Build and run the project

## 📚 About

Built as a university group project to demonstrate Object-Oriented Programming concepts through a real-world restaurant management system with role-based access control.
