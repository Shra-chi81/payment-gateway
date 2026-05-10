
# 💳 Payment Gateway UI (Frontend Assignment)

A production-style payment gateway interface built using **Next.js (App Router)** and **TypeScript**, simulating real-world payment workflows including validation, retries, timeouts, and transaction history — without using any third-party payment SDKs.

---

## 🚀 Features

## 🚀 Live Demo

**Deployed URL:** [https://your-app.vercel.app](https://your-app.vercel.app)

**GitHub Repository:** [https://github.com/Shra-chi81/payment-gateway.git]

### ✅ Payment Form

* Real-time validation (onChange & onBlur)
* Card number auto-formatting (e.g. 4242 4242 4242 4242)
* Card type detection (Visa, Mastercard, Amex)
* CVV validation (3 or 4 digits based on card type)
* Expiry date validation (rejects past dates)
* Currency selector (INR / USD)

---

### 💳 Card Preview

* Live updating UI reflecting:

  * Card number
  * Cardholder name
  * Expiry date

---

### 🔄 Payment Lifecycle

Handles complete flow:

* Idle
* Processing
* Success
* Failed
* Timeout

---

### ⚡ Gateway Simulation

* Mock API built using Next.js Route Handler (`/api/pay`)
* Randomized responses:

  * 60% Success
  * 25% Failure (with reason)
  * 15% Timeout (delayed response)

---

### 🔁 Retry Logic

* Maximum 3 retry attempts per transaction
* Displays attempt count (e.g. Attempt 2 of 3)
* Disables retry after limit reached

---

### 🧾 Transaction History

* Stores:

  * Transaction ID
  * Amount
  * Status
  * Timestamp
* Persisted using `localStorage`
* Click to view transaction details

---

### 🆔 Idempotency

* Unique transaction ID generated using `crypto.randomUUID()`
* Same ID reused across retries to avoid duplication

---

## 🛠️ Tech Stack

* **Next.js (App Router)**
* **TypeScript**
* **Zustand** (State Management)
* **CSS / Tailwind (optional)**
* **Fetch API + AbortController**

---

## 📁 Project Structure

```bash
app/            # Next.js app & API routes
components/     # UI components
hooks/          # Custom hooks (logic)
store/          # Global state (Zustand)
utils/          # Helper functions
types/          # TypeScript types
```

---

## ⚙️ Setup Instructions

```bash
# Clone the repo
git clone <your-repo-url>

# Install dependencies
npm install

# Run development server
npm run dev
```

App runs on:
👉 http://localhost:3000

---

## ⚠️ Assumptions

* Payment gateway is simulated (no real transactions)
* Card validation is frontend-only
* Randomized API responses are used to mimic real scenarios

---

## 🧠 What I Focused On

* Clean architecture & separation of concerns
* Real-world payment edge cases (timeouts, retries)
* Smooth user experience with proper feedback
* Maintainable and scalable code structure

---

## 🔮 Future Improvements

* Add unit & integration tests
* Improve accessibility (ARIA enhancements)
* Add animations for better UX
* Support more card types & currencies
* Backend persistence for transaction history

---

## 📌 Notes

* No third-party payment SDKs used
* Fully frontend-driven payment simulation
* Designed to mimic real-world payment system behavior

---

## 🙌 Author

Built as part of a frontend assignment.


Zustand (state management) ✅ REQUIRED
npm install clsx (Helps avoid messy className logic)
npm install react-hook-form
