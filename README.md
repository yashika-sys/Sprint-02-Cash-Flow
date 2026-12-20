# CashFlow – Salary & Expense Tracker

CashFlow is a modern, responsive personal finance management web application that helps users track their salary, manage daily expenses, monitor their remaining balance, and plan their savings.

## 🚀 Features

- **Salary Management:** Add and manage monthly salary.
- **Expense Tracking:** Add, view, search, and delete expenses.
- **Real-Time Balance:** Automatically calculates total expenses and remaining balance.
- **Monthly Dashboard:** View monthly financial summaries.
- **Data Persistence:** Stores expense and salary data using LocalStorage.
- **Recurring Expenses:** Automatically manages recurring monthly expenses.
- **Expense Visualization:** Interactive charts using Chart.js.
- **Savings Goals:** Set and monitor savings targets.
- **Currency Converter:** Convert currencies using the Frankfurter API.
- **PDF Reports:** Download expense reports using jsPDF.
- **Low Balance Alert:** Displays a warning when the remaining balance falls below 10% of the salary.
- **Theme Options:** Switch between light and dark modes.
- **Responsive Design:** Works across desktop and mobile devices.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic and DOM manipulation |
| Node.js | Backend runtime |
| Express.js | REST API |
| MongoDB | Expense database |
| Mongoose | MongoDB object modeling |
| Chart.js | Data visualization |
| jsPDF | PDF report generation |
| Frankfurter API | Currency conversion |

## 📂 Project Structure

```text
Sprint-02-Cash-Flow/
│
├── index.html
├── dashboard.html
├── style.css
├── script.js
│
└── server/
    ├── models/
    │   └── Expense.js
    ├── server.js
    ├── package.json
    └── .env
```

## ⚙️ Installation and Setup

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project folder.

3. Install backend dependencies:

```bash
cd server
npm install
```

4. Configure MongoDB connection in the `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

5. Start the backend server:

```bash
npx nodemon server.js
```

6. Open the frontend using VS Code Live Server.

## 🎯 Sprint Objective

This project was developed as part of **Prodesk Internship – Sprint 02**, focusing on core JavaScript engineering concepts, DOM manipulation, event handling, data persistence, API integration, and backend database connectivity.

## 👩‍💻 Developer

Developed as part of the Prodesk Internship Program.

---

**CashFlow – Take Control of Your Money.**
