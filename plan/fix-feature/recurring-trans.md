Fix the recurring transactions functionality

# Features

- Add subCategoryId inside prisma mode of RecurringTransaction
- Remove bankAccountId with BankAccount relation from RecurringTransaction
- ***

# ✅ **Recurring Transaction — Full Functional Specification (Feed Into Cursor)**

---

# 1. **Entity Purpose**

`RecurringTransaction` represents a **template** for automatically generating future `Transaction` records on a repeating schedule.
It is _not_ an actual transaction itself — instead, it defines how and when real transactions should be created.

---

# 2. **Triggering Logic**

The system must run a scheduled check (daily / hourly / at app startup):

> **For each active recurring transaction, generate a new Transaction if its next occurrence is due.**

A recurring transaction is **due** when:

```
isActive = true
AND status != CANCELLED
AND startDate <= currentDate
AND (endDate is null OR currentDate <= endDate)
AND (lastProcessed is null OR next occurrence date <= currentDate)
```

---

# 3. **Frequency Interpretation**

Your enum `RecurringFrequency` must support these frequencies (extend if needed):

- **DAILY** → repeat every 1 day
- **WEEKLY** → repeat every 7 days
- **MONTHLY** → repeat every 1 month (same date number if possible)
- **YEARLY** → repeat every 1 year
- **CUSTOM-X-DAYS**, **CUSTOM-X-MONTHS** (if supported → use interval multipliers)

👉 If you only support simple frequencies, ignore custom rules.

---

# 4. **Next Occurrence Calculation**

Rules for computing **next occurrence date**:

### If `lastProcessed` is null:

```
nextOccurrence = startDate
```

### If `lastProcessed` is not null:

```
nextOccurrence = addFrequency(lastProcessed, frequency)
```

Where:

- DAILY → addDays(1)
- WEEKLY → addWeeks(1)
- MONTHLY → addMonths(1)
- YEARLY → addYears(1)

⚠️ Must handle edge cases:

- If adding a month results in invalid date (e.g., Feb 30), use last valid date of that month.
- If nextOccurrence < currentDate (missed cycles), generate only **one** transaction per run, not catch-up multiple.

---

# 5. **Transaction Creation Rules**

When a recurring transaction is due:

### Create a new `Transaction` with:

```
amount           = RecurringTransaction.amount
description      = RecurringTransaction.description
categoryId       = RecurringTransaction.categoryId
subCategoryId    = RecurringTransaction.subCategoryId
userId           = RecurringTransaction.userId
bankAccountId    = RecurringTransaction.bankAccountId
date             = nextOccurrence or currentDate (configurable)
recurringId      = RecurringTransaction.id
status           = COMPLETED
```

### After creation, update the recurring rule:

```
lastProcessed = nextOccurrence
status        = ACTIVE
updatedAt     = now()
```

---

# 6. **Skipping and Deactivation Rules**

### A recurring transaction must NOT generate if:

- `isActive = false`
- `status = CANCELLED`
- `endDate < currentDate`
- `user deleted the linked bank account` (optional rule)
- category or subcategory deleted (optional validation)

### When user manually deletes or disables:

```
isActive = false
status = CANCELLED
```

No future transactions are generated.

---

# 7. **Restarting Recurrence**

If user re-enables:

```
isActive = true
status = PENDING or ACTIVE
```

`next occurrence = lastProcessed ? addFrequency(lastProcessed) : startDate`

---

# 8. **Edge Case Rules**

### 8.1 Past-due start date

If `startDate` is in the past and `lastProcessed` is null:

- Do NOT generate multiple past transactions
- Only generate **one** transaction at next scheduler run

### 8.2 End date passed

If:

```
endDate exists AND endDate < currentDate
```

Then:

```
do not generate future transactions
status = COMPLETED
```

### 8.3 Changing amount/frequency

If user edits recurring template:

- Only **future** generated transactions use updated values.
- Past `Transaction` records stay unchanged.

### 8.4 Bank Account Not Provided

If `bankAccountId = null`, app must:

- Either allow unassigned transactions
- OR prevent creation (your choice)

---

# 9. **Status Field Rules**

Based on your `TransactionStatus`, rules should be:

| Status        | Meaning                                   | Behavior                        |
| ------------- | ----------------------------------------- | ------------------------------- |
| **PENDING**   | rule created but not processed yet        | scheduler must process when due |
| **ACTIVE**    | processed at least once and still ongoing | continue generating             |
| **COMPLETED** | rule reached `endDate`                    | no more generation              |
| **CANCELLED** | disabled by user                          | never generate again            |

---

# 10. **Scheduler Behavior**

### Recurring Scheduler runs:

- Every 24h (recommended)
- OR every time app boots
- OR manually via API trigger

### Scheduler steps:

```
1. Fetch all recurring transactions where isActive = true
2. For each row:
   a. Determine nextOccurrence
   b. If due, create Transaction
   c. Update lastProcessed
   d. If nextOccurrence > endDate, set status = COMPLETED
```

---

# 11. **Prisma Queries You Should Implement**

### Find due recurring rules:

```ts
await prisma.recurringTransaction.findMany({
  where: {
    isActive: true,
    OR: [{ status: "PENDING" }, { status: "ACTIVE" }],
    startDate: { lte: now },
    OR: [{ endDate: null }, { endDate: { gte: now } }],
  },
});
```

---

# 12. **API Endpoints Recommended**

### POST `/api/recurring`

Create recurring rule.

### PUT `/api/recurring/:id`

Update template.

### PATCH `/api/recurring/:id/toggle`

Enable/disable.

### POST `/api/recurring/process`

Manual run of scheduler (for debugging).

---

# 13. **UI Behaviors (Optional but Recommended)**

- Show next occurrence date for each recurring rule.
- Show last processed date.
- Show total future projection (e.g., "Rent ₹15,000 every month").
- Allow pausing recurring rules.

---

# 14. **Testing Requirements**

Cursor should generate tests for:

- Daily recurrence triggers correctly.
- Monthly recurrence handles 28/30/31 edge cases.
- Disabled recurring rules don’t process.
- Completed rules stop processing.
- Editing recurring amounts updates future only.
- Correct linking of bankAccountId, categoryId.

---

# 15. **Performance Requirements**

- Do NOT generate catch-up transactions for each missed period.
- Do NOT process inactive or cancelled rows.
- Use indexing:

  ```
  @@index([userId, frequency])
  ```

- Processing must be idempotent (safe if scheduler runs twice).

---

# ✔️ Done

If you want, I can also generate:

✅ Example Next.js API routes
✅ Cursor-ready code comments
✅ Scheduler (cron) implementation for Vercel / local
✅ Step-by-step flowchart image
Just tell me.
