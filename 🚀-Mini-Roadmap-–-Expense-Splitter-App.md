## Technology
* Frontend: React + Tailwind, S3+Cloud
* Backend: Django FastAPI, Elastic Beanstalk or ECS Fargate, SNS*, API Gateway + Cognito, 
* DB: PostgreSQL
* Devops: IAM Roles, Cloudwatch, AWS Budgets.

*Advanced

## 🔹 Core Features (MVP – must-have)

* **User Accounts & Authentication**

  * Sign up/login with email (+Google).
* **Groups & Friends**

  * Create groups (e.g., "Trip to Cebu", "Office Lunch").
  * Add friends to groups 
  * Add friends
  * Maintain a friend list.
* **Add Expenses**

  * Record an expense with description, date, payer, category and amount.
  * Assign participants (split equally or split unequally - type actual value).
* **Automatic Balance Calculation**

  * Track who owes whom.
  * Show net balance for each user.
* **Settle Up**

  * Record payments when someone pays back (cash, bank transfer, etc.).

---

## 🔹 Nice-to-Have Features

* **Multiple Currencies**

  * Handle expenses in different currencies (auto-convert if possible).

* **Notifications**

  * Notify users about new expenses or pending dues.
* **Simple Reports**

  * Monthly/weekly expense summary by category or group.
* **Smart Settlement Suggestions**

  * Minimize number of transactions to settle all debts.
* **Proof of Payment Pic**

  * Upload proof of payment upon settling
---

## 🔹 Advanced Features (premium/scale-up)

* **Recurring Expenses**

  * Auto-split rent, subscriptions, utilities.
* **Bill Scanning / OCR**

  * Upload receipt → app extracts amount & splits.
* **Integrations**

  * Pay directly via GCash, PayPal, or bank API.
* **Offline Mode with Sync**

  * Add expenses offline, sync when online.
* **Analytics & Insights**

  * Spending trends, top categories, personal vs. group expenses.

* **Export**

  * Export balances/expenses to CSV or PDF.

***

# 🚀 Mini Roadmap – Expense Splitter App

## **Phase 1 – Setup & Foundation**

🔹 *Goal: Have a working skeleton with basic auth and database.*

* **Frontend (React / Next.js)**

  * [x] [Set up project structure (React + Tailwind)](https://github.com/FarmersClub/ExpenseSplitterApp/issues/2).
  * [ ] Create login/signup pages.
  * [ ] Build reusable components (Navbar, Button, Card).
  * [ ] Connect forms to backend API.

* **Backend (Django x FastAPI)**

  * [ ] Initialize project + environment setup.
  * [ ] Design database schema (Users, Groups, Expenses, Balances).
  * [ ] Implement authentication (JWT-based).
  * [ ] CRUD APIs: Users, Groups, Friends.

* **AWS/DevOps**

  * [ ] Set up AWS account + IAM roles.
  * [ ] [Use **RDS (Postgres)** for database.](https://github.com/FarmersClub/ExpenseSplitterApp/issues/5)
  * [ ] Host backend on **Elastic Beanstalk** or **ECS Fargate**.
  * [ ] Host frontend on **S3 + CloudFront**.

---

## **Phase 2 – Core Expense Features**

🔹 *Goal: Add and split expenses with balances.*

* **Frontend**

  * [ ] Group dashboard (list of groups).
  * [ ] Add expense form (amount, description, payer, participants).
  * [ ] Show balances per group.
  * [ ] Basic “settle up” page.

* **Backend**

  * [ ] API to add expenses (split equally/custom).
  * [ ] Logic for calculating balances per user.
  * [ ] API for settling up (recording repayments).

* **AWS/DevOps**

  * [ ] Enable CI/CD (GitHub Actions → AWS).
  * [ ] Configure CloudWatch logging & monitoring.

---

## **Phase 3 – Nice-to-Have Features**

🔹 *Goal: Improve usability & reporting.*

* **Frontend**

  * [ ] Expense categories + filters.
  * [ ] Notifications (new expense added, reminders).
  * [ ] Reports page (monthly summary, pie chart).

* **Backend**

  * [ ] Add categories/tags to expenses.
  * [ ] Notification service (email via SES or push).
  * [ ] Reports API (aggregate spending by user/category).

* **AWS/DevOps**

  * [ ] Use **SNS** for notifications.
  * [ ] Enable **CloudFormation/Terraform** for infra as code.
  * [ ] Secure APIs with **API Gateway + Cognito (optional)**.

---

## **Phase 4 – Advanced Features (Stretch Goals)**

🔹 *Goal: Add polish & scale features.*

* **Frontend**

  * [ ] Multi-currency support with auto-conversion.
  * [ ] Bill scanning (upload receipt, OCR integration).
  * [ ] Offline mode (PWA).

* **Backend**

  * [ ] Settlement optimization algorithm.
  * [ ] Integrations with GCash/PayPal API.
  * [ ] OCR microservice (Textract).

* **AWS/DevOps**

  * [ ] Deploy OCR service with **Lambda + S3 + Textract**.
  * [ ] Autoscaling for backend (ECS + ALB).
  * [ ] Cost monitoring with **AWS Budgets**.
