# Selenium Python Automation Framework

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Selenium](https://img.shields.io/badge/Selenium-4.44.0-green)
![PyTest](https://img.shields.io/badge/PyTest-9.0.3-orange)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red)
![Framework](https://img.shields.io/badge/Framework-POM-purple)

## 📌 Project Overview

This project is a scalable and maintainable web automation testing framework developed using Python, Selenium WebDriver, and PyTest.

The framework automates an e-commerce web application by validating critical user workflows such as login, product selection, checkout, and country selection.

The automation framework is built using the **Page Object Model (POM)** design pattern and supports:

* Data-driven testing using JSON
* Cross-browser execution
* Screenshot capture on failure
* HTML reporting
* Jenkins CI/CD integration

---

## 🎯 Project Objective

The main objective of this project is to reduce manual testing effort by automating repetitive regression test scenarios of a web application.

This framework helps to:

* Improve test execution speed
* Increase application reliability
* Support reusable automation components
* Enable scalable test automation architecture
* Simplify debugging using screenshots and reports
* Integrate automated execution using Jenkins

---

## 🚀 Features

✅ Automated Login Validation
✅ Product Purchase Workflow Automation
✅ Data-Driven Testing using JSON
✅ Cross-Browser Testing (Chrome & Firefox)
✅ Page Object Model (POM) Framework
✅ HTML Report Generation
✅ Screenshot Capture on Test Failure
✅ Jenkins Integration for CI/CD
✅ Reusable Utilities and Page Classes
✅ Dynamic Country Selection Handling

---

## 🛠️ Tech Stack

| Technology         | Version              |
| ------------------ | -------------------- |
| Python             | 3.14                 |
| Selenium WebDriver | 4.44.0               |
| PyTest             | 9.0.3                |
| Jenkins            | CI/CD                |
| JSON               | Test Data Management |
| HTML Reports       | Reporting            |
| Git & GitHub       | Version Control      |

---

## 🌐 Application Under Test

Website Used for Automation:

[https://rahulshettyacademy.com/loginpagePractise/](https://rahulshettyacademy.com/loginpagePractise/)

---

## 📂 Framework Structure

```bash
Web-Automation/
│
├── pages/                 # Page Object classes
├── tests/                 # Test cases
├── testdata/              # JSON test data files
├── utilities/             # Utility/helper methods
├── screenshots/           # Failed test screenshots
├── reports/               # HTML execution reports
├── conftest.py            # PyTest fixtures and browser setup
├── pytest.ini             # PyTest configuration
├── requirements.txt       # Project dependencies
└── README.md
```

---

## 🔄 Automated Workflow

The automation framework performs the following workflow:

1. Launch browser
2. Open web application
3. Read login credentials from JSON file
4. Login using provided credentials
5. Add products to cart:

   * iPhone
   * Samsung
6. Proceed to checkout
7. Select country using partial text input

Example:

```python
ind → India
```

8. Complete checkout process
9. Execute same flow with multiple test datasets

---

## 📁 Data-Driven Testing

The framework uses external JSON files for storing:

* Username
* Password
* Product names
* Test datasets

### Example JSON Test Data

```json
[
  {
    "username": "rahulshettyacademy",
    "password": "learning",
    "product": "iphone"
  }
]
```

---

## 📸 Screenshot Capture on Failure

Whenever a test case fails:

* Screenshot is captured automatically
* Attached inside HTML report
* Stored in:

```bash
/screenshots
```

This helps in faster debugging and failure analysis.

---

## 📊 HTML Reporting

Detailed HTML execution reports are generated after test execution.

### Reports Include:

* Pass/Fail Summary
* Execution Details
* Logs
* Failure Screenshots
* Test Execution Status

### Report Location

```bash
/reports
```

---

## 🌍 Browser Support

Supported browsers:

* Google Chrome
* Mozilla Firefox

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/selenium-python-pom-framework.git
```

### 2️⃣ Navigate to Project Directory

```bash
cd selenium-python-pom-framework
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Execute Test Cases

### Run All Tests

```bash
pytest -v -s
```

### Generate HTML Report

```bash
pytest --html=reports/report.html
```

### Run on Chrome

```bash
pytest --browser chrome
```

### Run on Firefox

```bash
pytest --browser firefox
```

---

## 🔧 Jenkins Integration

This project is integrated with Jenkins to support:

* Automated test execution
* Scheduled builds
* Continuous Integration (CI)
* Automated report generation
* Regression suite execution

---

## 🧩 Framework Design Pattern

### Page Object Model (POM)

The framework follows the Page Object Model architecture to:

* Separate locators from test logic
* Improve code maintainability
* Reduce code duplication
* Increase framework scalability
* Improve readability

---

## ⚡ Challenges Solved

During development of this framework, the following automation challenges were addressed:

* Handling dynamic web elements
* Cross-browser execution management
* Reusable page object implementation
* Data-driven execution using JSON
* Screenshot handling during failures
* HTML report customization
* Browser synchronization and waits
* Managing scalable framework architecture

---

## 📈 Future Enhancements

* Selenium Grid Integration
* Docker Support
* Parallel Test Execution
* Allure Reporting
* GitHub Actions CI/CD
* API Testing Integration
* Headless Browser Execution
* Cloud Execution Support

---

## 👨‍💻 Author

Nithish U

---

## ⭐ Contribution

Feel free to fork this repository, raise issues, or contribute improvements.
