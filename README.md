//FinTrack - Personal Finance Tracker
 //About the Project

FinTrack is a simple web-based application designed to help users track their daily income and expenses in one place. The main idea behind building this project was to understand how real-world applications manage data, user sessions, and UI updates ,without relying on heavy frameworks or backend servers.

In college, most projects either focus too much on theory or use complex setups that hide the actual logic. So this project keeps things intentionally simple:

No backend
No database server
No build tools

Everything runs directly in the browser.

The goal was to simulate how a real finance tracking system works while keeping full control over the logic.

//Why This Project Was Built

Managing personal finances is something most students ignore until it becomes a problem. There’s no easy way to:

Track where money is going
Separate income vs expenses
Maintain a history of transactions

This project solves that by giving a basic but functional system where:

Users can record transactions
View their balance in real-time
Analyze spending patterns

From a development perspective, it helped in understanding:

How frontend apps manage state without a backend
How authentication logic works (even if simulated)
How data persistence works using browser storage

//Core Functionality (How It Actually Works)

1. User Authentication (Simulated)

There is no real backend, so user data is stored in localStorage.

When a user signs up -> their data is saved in the browser
When logging in -> credentials are matched from stored data
Session is maintained using localStorage

This mimics basic backend authentication logic.

2. Transaction Management

Users can:

Add income
Add expenses
Assign categories (Food, Travel, etc.)
Add description and date

Each transaction is stored as an object like:

{
  id,
  type (income/expense),
  amount,
  category,
  description,
  date
}

All transactions are saved in localStorage and retrieved whenever needed.

3. Balance Calculation

The balance is dynamically calculated:

Total Income = sum of all income transactions
Total Expense = sum of all expense transactions
Balance = Income - Expense

This updates instantly whenever a transaction is added or deleted.

4. Transaction History
Displays all transactions in a table
Color-coded (income vs expense)
Allows filtering
Supports deletion with confirmation

This helps users track past activity easily.

5. UI Feedback (Important for UX)

Instead of silent actions, the app gives feedback:

Toast notifications (success/error)
Animated balance updates
Clear visual distinction between actions

This makes the app feel interactive, not static.

 Technologies Used (Explained Simply)
React (via CDN)

Used for building UI components.

Why CDN?

No setup required
Works directly in browser
Good for learning core concepts without complexity
Babel (Browser Compiler)

Since browsers don't understand JSX directly:

Babel converts JSX -> JavaScript in real time
Plain CSS

No frameworks like Bootstrap or Tailwind.

Reason:

Full control over styling
Better understanding of layout, spacing, and responsiveness
localStorage

Acts as a fake backend.

Used for:

Storing users
Storing transactions
Maintaining session

Limitation:

Data stays only in the same browser
No real security
Google Fonts

Used for better UI appearance:

Syne
DM Sans
 Code Understanding (Simple View)

Instead of mixing everything, the project is divided logically:

storage.js-> Handles all data operations (like a backend)
categories.js -> Stores category list and colors
index.html-> Contains all React components

Think of it like:

storage.js = database logic
React components = UI + interaction
// What This Project Teaches

This is not just a UI project. It covers:

Component-based architecture (React)
State handling without Redux/backend
CRUD operations (Create, Read, Delete)
Basic authentication flow
Data persistence in browser
UI/UX fundamentals