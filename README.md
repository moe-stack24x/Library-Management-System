📚 Library Management System

A C# Windows Forms Library Management Application built following the 3-Tier Architecture pattern and utilizing ADO.NET for SQL Server database operations.

---

🏗️ Architecture Overview

This project follows the 3-Tier Software Architecture to ensure separation of concerns, maintainability, and scalability.

🖥️ Presentation Layer

LibraryManagementSystem

Windows Forms UI responsible for:

- User interactions
- Form validation
- Data visualization
- Managing application forms

🧠 Business Logic Layer

LibraryManagementSystem.Business

Responsible for:

- Business rules
- Entity management
- Processing application logic
- Connecting the Presentation Layer with the Data Access Layer

🗄️ Data Access Layer

LibraryManagementSystem.DataAccess

Responsible for database operations using ADO.NET:

- "SqlConnection"
- "SqlCommand"
- "SqlDataReader"
- "DataTable"

---

✨ Features

📚 Books

- ➕ Add books
- ✏️ Edit books
- 🗑️ Delete books
- 🔗 Assign books to authors and categories
- 📊 Track book availability

👤 Members

- ➕ Add members
- ✏️ Edit members
- 🗑️ Delete members
- 👀 View members

✍️ Authors & Categories

- ➕ Add authors and categories
- ✏️ Edit authors and categories
- 🗑️ Delete authors and categories

🔄 Borrowing & Returning

- 📖 Borrow books for members
- 🚫 Prevent borrowing unavailable books
- 🔴 Automatically mark borrowed books as unavailable
- 🔄 Return borrowed books
- 📅 Automatically record the return date
- 🟢 Automatically mark returned books as available
- 📊 Track borrowing status

---

🗄️ Database

The application uses Microsoft SQL Server with a database containing the following main tables:

- "Authors"
- "Categories"
- "Books"
- "Members"
- "Borrowings"

The "Borrowings" table connects books and members using foreign key relationships.

Database Scripts

The database scripts are available in the "DataBase" folder:

- "LibraryManagementSystem.sql"
- "LibraryManagementSystem_Full.sql"

The full database script includes database objects and data, provided that it was exported using the Schema and data option.

You can use these scripts to create and configure the database through SQL Server Management Studio (SSMS).

---

🔗 Relationships

- One Author → Many Books
- One Category → Many Books
- One Member → Many Borrowings
- One Book → Many Borrowing Records

---

🛠️ Tech Stack

Technology| Usage
C#| Application development
.NET Framework| Application framework
Windows Forms| Graphical User Interface
ADO.NET| Database access
Microsoft SQL Server| Database
Visual Studio| Development Environment
3-Tier Architecture| Application architecture

---

🚀 Getting Started

1. Clone the Repository

git clone <your-repository-url>

2. Open the Project

Open the solution in Visual Studio.

3. Configure the Database

1. Open SQL Server Management Studio (SSMS).
2. Locate the database scripts in the "DataBase" folder.
3. Use the full database script to create the database, tables, relationships, and included data.
4. Update the connection string in "clsDataAccessSettings" according to your SQL Server instance.

4. Run the Application

Build and run the project using Visual Studio.

---

🎯 Purpose

This project was developed to practice and demonstrate:

- Object-Oriented Programming
- 3-Tier Architecture
- ADO.NET
- SQL Server database operations
- CRUD operations
- Foreign key relationships
- Windows Forms development
- Library borrowing and returning logic

---

👨‍💻 Author

Mohammad

Built as a learning project while studying Course 18: C# & Database Connectivity (ADO.NET) in the Programming Advices Roadmap.
