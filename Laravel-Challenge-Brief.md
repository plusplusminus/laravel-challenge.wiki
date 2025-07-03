## Welcome

### What We're Looking For
- Clean, maintainable code
- Thoughtful architecture decisions
- Effective problem-solving approaches
- Clear documentation
- Testing strategy
- Communication skills

### After Submission
1. Send your code repository link to admin@plusplusminus.co.za + melissa@plusplusminus.co.za
2. We'll review your submission
3. You'll be invited to a 45-minute discussion where you'll:
   - Walk us through your solution
   - Explain your technical decisions
   - Discuss potential improvements
   - Share your experience with the challenge

## Important Notes

- Feel free to use any additional libraries or tools you're comfortable with
- Focus on quality over quantity
- Don't hesitate to make practical compromises, but document your decisions
- Reach out if you have any questions at admin@plusplusminus.co.za + melissa@plusplusminus.co.za

## Submission Timeline
- You can choose how much time you (can/want to) spend on this challenge - we understand that you have an existing position and other commitments also
- Please communicate the expected timeline as soon as you are ready
- Let us know if you need any accommodations or have scheduling constraints

## Getting Started
1. Create a new private repository
2. Build your solution
3. Add a comprehensive README
4. Share repository access with [GitHub username/email]

Good luck! We're excited to see your solution and discuss it with you. 

## **Code Challenge: Debit Card & Loan Service Implementation**

### **Objective**
Develop a RESTful API with feature tests for managing debit cards, debit card transactions, and a loan repayment service. The goal is to write clean, well-tested code while implementing the required business logic from scratch.

---

## **Challenge #1: Debit Card & Transactions API**
### **Overview**
You need to implement an API that allows customers to manage their debit cards and transactions. The system should enforce access control, ensuring customers can only interact with their own debit cards and transactions.

### **Business Logic**
- Each **customer** can have multiple **debit cards**.
- Each **debit card** can have multiple **transactions**.
- Customers should be able to:
  - **Create, update, read, and delete** their own debit cards.
  - **Create and read** transactions for their own debit cards.

### **Endpoints**
#### **Debit Cards**
- `GET /debit-cards` – List all debit cards owned by the authenticated customer.
- `POST /debit-cards` – Create a new debit card.
- `GET /debit-cards/{id}` – Get details of a specific debit card.
- `PUT /debit-cards/{id}` – Update an existing debit card.
- `DELETE /debit-cards/{id}` – Delete a debit card.

#### **Debit Card Transactions (Bonus)**
- `GET /debit-card-transactions` – List all transactions for the authenticated customer's debit cards.
- `POST /debit-card-transactions` – Create a transaction for a debit card.
- `GET /debit-card-transactions/{id}` – Get details of a specific transaction.

### **Requirements**
- Implement **feature tests** covering both positive and negative scenarios.
- Enforce **access control** (a customer can only manage their own debit cards and transactions).
- Ensure **validations** are in place for creating and updating debit cards/transactions.
- Implement **database persistence** for debit cards and transactions.

### **Expected Deliverables**
- A **working RESTful API**.
- A **test suite** verifying the business rules and validation constraints.
- Use of **database migrations, models, controllers, request validation, policies, and resources**.

---

## **Challenge #2: Loan Service**
### **Overview**
Develop a **Loan Service** that manages loan repayments, ensuring customers can repay their loans in scheduled instalments.

### **Business Logic**
- Each **customer** can take a **loan** with a **fixed term of 3 or 6 months**.
- Each loan has **scheduled repayments** (monthly payments).
- A loan can be **repaid partially or in full** through received payments.
- The system should track **remaining balances** based on payments made.

### **Example**
Loan: **$3,000 for 3 months**, created on **2021-01-01**
- **Scheduled Repayments**:
  - $1,000 due on **2021-02-01**
  - $1,000 due on **2021-03-01**
  - $1,000 due on **2021-04-01**

A customer can repay:
- **Full amount** per instalment (e.g., $1,000 per month).
- **Partial payments** (e.g., $500 now, $500 later).

### **Requirements**
- Implement the following:
  - **Loan model** (tracks loan details, total amount, duration).
  - **ScheduledRepayment model** (tracks each repayment due).
  - **ReceivedRepayment model** (tracks payments made by the customer).
  - **LoanService class** to handle repayments and track remaining balance.
- **Unit tests must pass** – the test suite will validate your implementation.

### **Expected Deliverables**
- **A fully functional Loan Service** that can handle:
  - Loan creation.
  - Scheduled repayments generation.
  - Handling of received repayments (partial and full).
  - Loan balance tracking.
- **A complete test suite** covering different repayment scenarios.

---

## **General Guidelines**
- Use **Test-Driven Development (TDD)** – start by writing tests before implementation.
- Use **clean architecture** principles (controllers, services, repositories).
- Implement **database migrations, models, controllers, and request validation**.
- Ensure **API responses** follow standard HTTP conventions.

### **Bonus Points**
- Implement **Swagger documentation** for API endpoints.
- Add **rate limiting and security measures**.
- Use **Laravel Policies or middleware** to enforce access control.

---

## For Candidates: Frequently Asked Questions

**Q: Can I use additional libraries or tools not mentioned?**
A: Yes, feel free to use any tools you're comfortable with. Just document your choices.

**Q: What if I don't complete all features?**
A: Focus on quality over quantity. It's better to have fewer well-implemented features than many incomplete ones.

**Q: Can I reach out for clarification?**
A: Absolutely! Email admin@plusplusminus.co.za with any questions.

**Q: What if I need more time?**
A: Let us know if you need accommodations or have scheduling constraints. We're flexible.

---

## **Evaluation Criteria**
- **Code Quality**: Clean, maintainable, and well-structured.
- **Testing**: Proper test coverage with both **positive and negative** cases.
- **Business Logic Implementation**: Fulfills all requirements correctly.
- **Security**: Ensures customers can only access their own data.

---

## **Getting Started**
1. Set up a new **Laravel project**.
2. Write **tests first** before implementing features.
3. Implement **database migrations, models, controllers, policies, and services**.
4. Run tests regularly to ensure correctness.

Good luck! 🚀