# 🧪 Playwright E-Commerce Automation Framework

## 📌 Project Overview
This project is a **robust end-to-end automation testing framework** built using **Playwright with TypeScript**.  
It automates critical user journeys of an **E-Commerce web application** to ensure functionality, stability, and cross-browser compatibility.

The framework follows **industry best practices** such as **Page Object Model (POM)**, **reusable fixtures**, and **CI/CD integration**, making it scalable and maintainable.

**Demo Application Used:**  
🔗 https://demo.nopcommerce.com

---

## 🚀 Tech Stack
- **Language:** TypeScript  
- **Automation Tool:** Playwright  
- **Test Runner:** Playwright Test  
- **Design Pattern:** Page Object Model (POM)  
- **Reporting:** Playwright HTML Report  
- **CI/CD:** GitHub Actions  
- **Browsers:** Chromium, Firefox, WebKit  

---

## 📂 Project Structure
```text
playwright-automation/
│
├── .github/workflows/
│   └── playwright.yml
│
├── src/
│   ├── pages/
│   │   ├── LoginPage.ts
│   │   ├── HomePage.ts
│   │   ├── ProductPage.ts
│   │   └── CheckoutPage.ts
│   │
│   ├── tests/
│   │   ├── login.spec.ts
│   │   ├── cart.spec.ts
│   │   └── checkout.spec.ts
│   │
│   ├── fixtures/
│   │   └── baseFixture.ts
│   │
│   └── utils/
│       ├── testData.ts
│       └── helpers.ts
│
├── playwright.config.ts
├── package.json
├── tsconfig.json
├── .env
└── README.md
```
## 🧪 Test Scenarios Covered
- ✅ User Registration
- ✅ User Login & Logout
- ✅ Product Search & Filtering
- ✅ Add to Cart & Remove from Cart
- ✅ Checkout Process
- ✅ Order Confirmation
- ✅ Cross-browser Testing
- ✅ Parallel Test Execution

## ⚙️ Framework Features
- ✔ Page Object Model for maintainability
- ✔ Reusable fixtures
- ✔ Screenshot capture on failure
- ✔ Video recording on failure
- ✔ Cross-browser execution
- ✔ Parallel execution support
- ✔ Environment-based configuration
- ✔ CI/CD integration with GitHub Actions
## ▶️ How to Run Tests Locally
### 🔹 Prerequisites
- Node.js (v18 or above)
- npm
### 🔹 Install Dependencies
```text
npm install
```
### 🔹 Install Playwright Browsers
```text
npx playwright install
```
### 🔹 Run All Tests
```text
npx playwright test
```
### 🔹 Run Tests in Headed Mode
```text
npx playwright test --headed
```
### 🔹 Run Tests for a Specific Browser
```text
npx playwright test --project=Chromium
```
## 📊 Test Report
After execution, an HTML report is generated automatically.
### 🔹 View Report
```text
npx playwright show-report
```
## 📌 Report Includes
- Test execution summary
- Screenshots for failed tests
- Video recordings
- Error logs
## 🔄 CI/CD Pipeline
This project uses GitHub Actions to execute tests automatically on:
- Every push
- Every pull request
## 🔹 Pipeline Capabilities
- Automated test execution
- Cross-browser validation
- HTML report artifact upload
## 🔐 Environment Configuration
Environment variables are managed using a .env file.
Example
```text
BASE_URL=https://demo.nopcommerce.com
USERNAME=testuser@gmail.com
PASSWORD=Password@123
```
## 🧠 Key Learning Outcomes
- Hands-on experience with Playwright automation
- Designing scalable test automation frameworks
- Writing maintainable tests using Page Object Model
- CI/CD automation using GitHub Actions
- Real-world E2E testing experience
## 📌 Future Enhancements
- 🔹 API testing integration
- 🔹 Allure reporting
- 🔹 Visual regression testing
- 🔹 Docker support
- 🔹 Cloud execution (BrowserStack / Sauce Lab
## 👨‍💻 Author
- Amrutesh Ganesh Chopade
 📍 Pune, India
 💼 Program Analyst / SDET Aspirant
