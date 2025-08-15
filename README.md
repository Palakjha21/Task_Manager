# Task Manager

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-4B8BBE?style=for-the-badge&logo=java&logoColor=white)
![NetBeans](https://img.shields.io/badge/NetBeans-1B6AC6?style=for-the-badge&logo=apache-netbeans-ide&logoColor=white)

A modern, intuitive desktop task management application built with Java Swing.

[Features](#features) •
[Installation](#installation) •
[Usage](#usage) •
[Screenshots](#screenshots) •
[Contributing](#contributing)

</div>

---

## 📋 Overview

Task Manager is a comprehensive desktop application designed to help users efficiently organize and manage their daily tasks. Built with Java Swing, it provides a clean, user-friendly interface with robust functionality for task creation, editing, and organization.

## ✨ Features

### 🔐 **Secure Authentication**
- User login system with username/password protection
- Default credentials: `admin` / `admin`

### 📝 **Complete Task Management**
- ➕ **Add Tasks**: Create new tasks with title, description, priority, and due date
- ✏️ **Edit Tasks**: Modify existing task details
- 🗑️ **Delete Tasks**: Remove completed or unnecessary tasks
- 📊 **Priority Sorting**: Automatic task organization by priority level

### 💾 **Data Persistence**
- File-based storage system (`tasks.txt`)
- Automatic save/load functionality
- Data preservation across application sessions

### 🎨 **User Interface**
- Clean, intuitive Swing-based GUI
- Custom icons for enhanced user experience
- Responsive table-based task display
- Professional dialog boxes for task operations

## 🛠️ Technologies

| Technology | Purpose |
|------------|---------|
| **Java** | Core programming language |
| **Swing** | GUI framework |
| **File I/O** | Data persistence |
| **NetBeans** | Development IDE |

## 📦 Installation

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Any Java IDE (NetBeans recommended) or command line

### Quick Start

#### Method 1: Command Line
```bash
# Clone the repository
git clone https://github.com/Palakjha21/Task-Manager.git

# Navigate to the project directory
cd Task-Manager

# Navigate to source directory
cd src

# Compile the Java files
javac *.java

# Run the application
java TM
```

#### Method 2: NetBeans IDE
```bash
# Clone the repository
git clone https://github.com/Palakjha21/Task-Manager.git

# Open NetBeans IDE
# File → Open Project → Select the Task-Manager folder
# Right-click on the project → Clean and Build
# Right-click on the project → Run
```

## 🚀 Usage

### Getting Started
1. **Launch the application**
2. **Login** with credentials:
   - Username: `admin`
   - Password: `admin`
3. **Start managing your tasks!**

### Task Operations

#### Adding a New Task
1. Click the "Add" button
2. Fill in the task details:
   - **Title**: Brief task name
   - **Description**: Detailed task information
   - **Priority**: High, Medium, or Low
   - **Due Date**: Format `YYYY-MM-DD`
3. Click "OK" to save

#### Editing a Task
1. Select a task from the table
2. Click the "Edit" button
3. Modify the desired fields
4. Save changes

#### Deleting a Task
1. Select a task from the table
2. Click the "Delete" button
3. Confirm the deletion

## 📱 Screenshots

*[Add screenshots of your application here]*

## 🏗️ Project Structure

```
Task-Manager/
├── src/
│   ├── TM.java           # Main application file
│   ├── TM.form           # NetBeans form file
│   └── icons/            # Application icons
├── nbproject/            # NetBeans project files
├── build.xml             # Ant build configuration
├── manifest.mf           # JAR manifest
└── README.md             # This file
```

## 🔧 Configuration

### Default Login Credentials
```java
Username: admin
Password: admin
```

### Data Storage
- Tasks are stored in `tasks.txt` in the application directory
- File format: CSV (Title, Description, Priority, Due Date)

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Development Setup
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Coding Standards
- Follow Java naming conventions
- Add comments for complex logic
- Maintain consistent code formatting
- Write descriptive commit messages

## 📈 Roadmap

- [ ] Database integration (MySQL/PostgreSQL)
- [ ] Multiple user support
- [ ] Task categories and tags
- [ ] Due date notifications
- [ ] Export functionality (PDF, CSV)
- [ ] Dark theme support
- [ ] Task search and filtering

## 🐛 Known Issues

- Date validation could be more robust
- UI scaling on high-DPI displays
- Memory optimization for large task lists

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Project Maintainer** - [Palakjha21](https://github.com/Palakjha21)

## 🙏 Acknowledgments

- Java Swing community for excellent documentation
- NetBeans IDE team for development tools
- Contributors who help improve this project

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/Palakjha21/Task-Manager/issues) section
2. Create a new issue with detailed information
3. Provide steps to reproduce any bugs

## 🔗 Related Projects

- [JavaFX Task Manager](https://github.com/example/javafx-task-manager)
- [Spring Boot Task API](https://github.com/example/spring-task-api)

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ using Java Swing

</div>