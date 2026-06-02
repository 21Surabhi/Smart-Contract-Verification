# Fuzzing Test Cases

## 1. Reentrancy Attack

Goal:
Attempt multiple withdrawals before state update.

Example Sequence:
deposit(100)
withdraw(100)
reenter()
withdraw(100)

Expected Result:
Attack should be detected or prevented.

---

## 2. Unauthorized Withdrawal

Goal:
Check if a non-owner can access restricted functions.

Example:
non_owner.withdraw()

Expected Result:
Transaction should fail.

---

## 3. Excess Withdrawal

Goal:
Attempt to withdraw more funds than available.

Example:
balance = 100
withdraw(1000)

Expected Result:
Transaction should fail.

---

## 4. Double Withdrawal

Goal:
Check if repeated withdrawals can bypass balance checks.

Example:
withdraw(50)
withdraw(50)
withdraw(50)

Expected Result:
Final withdrawal should fail.

---

## 5. Edge Value Testing

Goal:
Test extreme parameter values.

Examples:
withdraw(0)
withdraw(MAX_UINT)
deposit(MAX_UINT)

Expected Result:
Contract should remain safe.