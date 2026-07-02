# Project 5 - Continuous Integration Using Jenkins

## 📌 Project Overview

This project demonstrates the implementation of **Continuous Integration (CI)** using **Jenkins** and **Apache Maven**. Jenkins automates the build process by compiling the source code, packaging the application, and providing build status through its dashboard.

---

## 🎯 Objective

- Install and configure Jenkins.
- Create a Jenkins Freestyle Project.
- Build a Java Maven application.
- Automate the build process using Jenkins.
- Verify successful build execution.

---

## 🛠️ Technologies Used

- Jenkins
- Apache Maven 3.9.15
- Java 17
- Git
- GitHub
- Windows 11

---

## 📂 Project Structure

```
Project5-CI-Jenkins
│── src/
│── target/
│── pom.xml
│── README.md
```

---

## ⚙️ Jenkins Configuration

### Job Type

Freestyle Project

### Build Tool

Apache Maven

### Maven Goals

```
clean package
```

---

## ▶️ Build Process

1. Open Jenkins Dashboard.
2. Create a Freestyle Project.
3. Configure the Maven Build Step.
4. Execute **Build Now**.
5. View the Console Output.
6. Verify **BUILD SUCCESS**.

---

## 📦 Build Output

```
target/
└── Project5-CI-Jenkins-1.0-SNAPSHOT.jar
```

---

## 📸 Screenshots

Include the following screenshots in this repository.

- Jenkins Dashboard
- Freestyle Project Configuration
- Maven Build Configuration
- Build History
- Console Output (BUILD SUCCESS)
- Generated JAR File
- Project Structure

---

## ✅ Project Result

The Jenkins job successfully built the Maven application and generated the following artifact:

```
target/Project5-CI-Jenkins-1.0-SNAPSHOT.jar
```

**Build Status:** SUCCESS

---

## 📚 Learning Outcomes

- Jenkins Installation
- Continuous Integration
- Maven Build Automation
- Jenkins Freestyle Jobs
- Build Monitoring
- Console Log Analysis
- Troubleshooting Java Version Compatibility

---

## 👨‍💻 Author

**P. S. Malode**

DevOps Engineer (Fresher)
