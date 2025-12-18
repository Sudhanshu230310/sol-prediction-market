# 🧠 Solana Prediction Market (Anchor)

A **binary prediction market smart contract** built on **Solana** using the **Anchor framework**.
This contract allows users to lock collateral tokens, receive outcome tokens, and later redeem winnings once the market is settled.

---

## ✨ Features

* Create a prediction market with **two outcomes**
* Users can:

  * Deposit collateral and receive **Outcome A & Outcome B tokens**
  * Exit early by merging outcome tokens
  * Claim rewards after settlement
* Admin can:

  * Set the winning outcome
  * Set market expiration
* Fully **non-custodial & on-chain**

---

## 🏗️ How It Works (Simple Explanation)

1. **Market is created**
2. Users deposit collateral (e.g., USDC)
3. Users receive:

   * Outcome A tokens
   * Outcome B tokens
4. Admin declares the winning outcome
5. Holders of the winning tokens redeem collateral

> If you hold the winning outcome tokens → you get paid.

---

## 📦 Program Structure

```
programs/
 └── sol-prediction-market/
     ├── src/
     │   ├── lib.rs            # Program entry point
     │   ├── instructions/     # Instruction logic
     │   ├── state/            # Market state
     │   └── errors.rs         # Custom errors
```

---

## 🧩 Core Instructions

### 1️⃣ Initialize Market

Creates a new prediction market.

```rust
initialize_market(...)
```

* Sets expiration time
* Creates outcome token mints
* Creates collateral vault
* Assigns admin authority

---

### 2️⃣ Split Tokens (Place a Bet)

```rust
split_tokens(amount)
```

* User deposits collateral
* Receives equal amount of:

  * Outcome A tokens
  * Outcome B tokens

---

### 3️⃣ Merge Tokens (Exit Early)

```rust
merge_tokens(amount)
```

* Burns equal Outcome A & B tokens
* Returns collateral to the user
* Only allowed before market settlement

---

### 4️⃣ Set Winning Outcome (Admin Only)

```rust
set_winning_side(side)
```

* Declares the winning outcome
* Marks market as settled
* Stops further minting

---

### 5️⃣ Claim Rewards

```rust
claim_rewards(amount)
```

* Burns winning outcome tokens
* Transfers collateral from vault to user

---

## 🔐 Access Control

| Action            | Who Can Call          |
| ----------------- | --------------------- |
| Initialize Market | Admin                 |
| Split Tokens      | Anyone                |
| Merge Tokens      | Anyone                |
| Set Winner        | Admin                 |
| Claim Rewards     | Winning token holders |

---

## ⏱️ Market Rules

* ❌ No betting after expiration
* ❌ No winner change after settlement
* ❌ Cannot claim rewards before settlement
* ✅ Only winning tokens can be redeemed

---

## 🪙 Token Model

| Token            | Purpose                       |
| ---------------- | ----------------------------- |
| Collateral Token | Used for betting (e.g., USDC) |
| Outcome A Token  | Represents side A             |
| Outcome B Token  | Represents side B             |

---

## 🧪 Testing

```bash
anchor test
```

Make sure you have:

* Solana CLI
* Anchor installed
* Local validator running

---

## 🚀 Deployment

```bash
anchor build
anchor deploy
```

Update `declare_id!()` with your deployed program ID.

---

## 🛠️ Tech Stack

* **Solana**
* **Anchor Framework**
* **SPL Token Program**
* **Rust**

---

## ⚠️ Security Notes

* Admin controls winner selection (not oracle-based)
* No slashing or dispute mechanism
* Best used for **hackathons, demos, or MVPs**
* Not production-ready without audits

---

## 📌 Future Improvements

* Oracle-based settlement
* Multi-outcome markets
* Dynamic odds
* Frontend integration
* Governance-based resolution

---

## 📄 License

MIT License

---

## 🙌 Contributing

PRs and issues are welcome!
Feel free to fork and improve the project.
