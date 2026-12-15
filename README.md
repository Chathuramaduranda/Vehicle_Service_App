
# 🚗 Vehicle Service Management System

## 📌 Project Description

The Vehicle Service Management System is a desktop application developed using C# Windows Forms and SQL Server.

This system helps vehicle service centers manage customers, vehicles, services, service records, and reports efficiently.

The application provides a user-friendly interface to manage daily vehicle service center operations.

## ✨ Main Features

- 🔐 **Login System** - Secure login interface for system access.
- 📊 **Dashboard** - View important statistics and recent service records.
- 👤 **Customer Management** - Add, update, delete, and view customer details.
- 🚘 **Vehicle Management** - Manage vehicle information and customer details.
- 🔧 **Service Management** - Manage available services, costs, and durations.
- 📋 **Service Records** - Create and manage vehicle service records.
- 📈 **Reports** - View service summaries and customer and vehicle information.

## 🛠️ Technologies Used

| Technology | Description |
|---|---|
| C# | Programming Language |
| .NET Framework 4.7.2 | Application Framework |
| Windows Forms | User Interface |
| Microsoft SQL Server | Database |
| SQL Server LocalDB | Database Management |
| Visual Studio | Development Environment |

## 🗄️ Database

Database Name: `VehicleServiceDB`

Database Type: SQL Server LocalDB

The application uses the following main database tables:

- Customer
- Vehicle
- Services
- ServiceRecords

## 📂 Project Structure

```text
Vehicle_Service_App/
│
├── CustomerForm.cs
├── DashboardForm.cs
├── LoginForm.cs
├── ReportsForm.cs
├── ServiceForm.cs
├── ServiceRecordsForm.cs
├── VehicleForm.cs
│
├── Properties/
├── Resources/
│
├── VehicleServiceDB.mdf
├── App.config
└── Program.cs
```

## ⚙️ Installation & Setup

### 1. Download the Project

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Or download the ZIP file and extract it.

### 2. Open the Project

- Open Visual Studio.
- Open `Vehicle_Service_App.sln`.
- Wait until the project loads successfully.

### 3. Configure the Database

- Make sure SQL Server LocalDB is installed.
- Locate the `VehicleServiceDB.mdf` file.
- Open `App.config`.
- Update the database file path to match your computer.

Example:

```xml
connectionString="Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=YOUR_DATABASE_PATH\VehicleServiceDB.mdf;Integrated Security=True"
```

### 4. Run the Application

- Build the solution.
- Press `F5` to run the application.
- The Login Form will appear.

## 🔑 Login Details

**Default Login Credentials**

| Field | Value |
|---|---|
| Username | admin |
| Password | Abc@123 |

Note: These are the credentials currently configured in the application source code.

## 🎯 Project Objectives

- Reduce manual work in vehicle service centers.
- Maintain customer and vehicle information.
- Manage vehicle service details efficiently.
- Store and retrieve service records.
- Generate useful service reports.
- Improve service center management.

## 🚀 Future Improvements

- Online appointment booking.
- Customer registration and login.
- Email and SMS notifications.
- Payment management.
- PDF report generation.
- Improved user authentication and security.

## 👨‍💻 Developer

**Developed By:** Your Name

**Project Name:** Vehicle Service Management System

**Technology:** C# Windows Forms & SQL Server

## 📜 License

This project was developed for educational purposes.
