# JMeter Load Testing – Parabank Application

## 📌 Project Overview
This project demonstrates performance and functional testing using Apache JMeter on the Parabank demo banking application.

🔗 Application: https://parabank.parasoft.com/parabank

---

## 🎯 Objectives
- Register multiple users using JMeter
- Perform login load testing with concurrent users
- Use CSV Data Set Config for parameterization
- Validate responses using assertions
- Generate test results and reports

---

## 🛠 Tools & Components
- Apache JMeter 5.6.3
- CSV Data Set Config (data-driven testing)
- HTTP Cookie Manager (session handling)
- Response Assertion (validation)
- View Results Tree / Table (debugging)

---

## 🧪 Test Scenarios

### 1. User Registration
- Multiple users created using CSV file
- Parameters used:
  - firstName, lastName, username, password, etc.
- Assertion:
  - Verified response contains **"Customer Created"**

---

### 2. Login Load Test
- Simulated concurrent users logging in
- Unique credentials per user via CSV
- Assertion:
  - Verified response contains **"Accounts Overview"**
- Negative check:
  - Ensured error message is NOT present

---

## ⚙️ Test Configuration
- Thread Group: 100 users
- Ramp-up: (adjustable)
- Loop count: 1
- Protocol: HTTPS

---

## 📊 Results
- Successful login responses (HTTP 200)
- Assertions passed
- Session maintained using cookies

---

---

## 💡 Key Learnings
- Implemented data-driven testing using CSV
- Designed effective assertions for validation
- Handled session management with cookies
- Simulated concurrent user load
- Debugged common JMeter errors (CSV, assertions, protocol issues)

---

## 🚀 How to Run

1. Open JMeter
2. Load `Parabank.jmx`
3. Update CSV file path if needed
4. Run the test
5. View results in listeners or generate HTML report

---

## 📸 Sample Output
## 📸 Sample Output
![Test Result](screenshots/Result.png)
## 📁 Project Structure
