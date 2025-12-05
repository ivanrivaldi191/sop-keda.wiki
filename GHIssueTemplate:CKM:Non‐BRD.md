GitHub Issue Template ‐ CKM (NON‐BRD)
---

- [[Home]]
- [[BRD|GHIssueTemplate:CKM:BRD]] 

### 🔹 MINOR CHANGE REQUEST – CKM

**Title**  
> [Short, e.g. “Hide Overtime Field for Staff on Time Off Dashboard”]

---

### 1️⃣ WHAT & WHY (SINGKAT)

**What needs to change?**  
> [1–2 kalimat – apa yang diubah]

**Where (screen/module/report)?**  
> [Menu / page / module]

**Why (business reason)?**  
> [Kenapa perlu, dampak ke user/bisnis]

---

### 2️⃣ IMPACT (PASTIKAN MINOR)

- Touch DB structure? (new/changed table/field) → `Yes / No`  
- Touch core calculation / money / stock? → `Yes / No`  
- Touch external integration (Accurate/API/etc.)? → `Yes / No`  

**Impact notes (max 3 bullets):**

- [e.g. Only hide field for role = Staff]  
- […]  

> Jika ada jawaban **“Yes”** di atas, pertimbangkan pakai **Business Proposal Simplified**, bukan Minor.

---

### 3️⃣ SIMPLE BEHAVIOR / RULES

- [Rule 1 – e.g. Staff cannot see Overtime field in Time Off dashboard]  
- [Rule 2 – e.g. Manager+ still see and can edit Overtime field]  
- [Rule 3 – if any]  

---

### 4️⃣ EFFORT & TIMING (QUICK ESTIMATE)

- Dev: `~0.5 / 1 / 2` day(s)  
- QA: `~0.5 / 1` day(s)  
- Target release: `[Sprint / Date]`  

Label suggestion:  
- `type:minor-change` `area:[module]` `priority:low|medium`

---

### 5️⃣ RISKS (OPTIONAL, ONLY IF EXIST)

- [ ] None (purely cosmetic / very low risk)  
- [ ] Minor risk → explain:

`Risk:` [short]  
`Mitigation:` [quick action]

---

### 6️⃣ CHECKS

- [ ] Requirements confirmed with requester  
- [ ] No DB / money / stock impact  
- [ ] No new integration needed  
- [ ] QA scope understood (which screen to test)

---

### 7️⃣ APPROVAL (TICK IN COMMENTS)

- Dev Lead: `@name` → ✅ / ❌  
- QA Lead: `@name` → ✅ / ❌  
- PM/PO: `@name` → ✅ / ❌  

example
```bash
### 🔹 MINOR CHANGE REQUEST – CKM

**Title**  
> Credit Notes - Create print out template for credit notes document

---

### 1️⃣ WHAT & WHY

**What needs to change?**  
> Print out template for credit notes, use print out sales return as a reference.

**Where (screen/module/report)?**  
> Credit Notes & Refund

**Why (business reason)?**  
> User need a proper print out document for credit note especially approval column and customer address

---

### 2️⃣ IMPACT

- Touch DB structure? (new/changed table/field) → ` No`  
- Touch core calculation / money / stock? → `No`  
- Touch external integration (Accurate/API/etc.)? → `No`  

---

### 3️⃣ SIMPLE BEHAVIOR / RULES

- [User with accounting access can print document credit notes]  

---

### 4️⃣ EFFORT & TIMING (QUICK ESTIMATE)

- Dev: `~0.5` day(s)  
- QA: `~0.5 ` day(s)  
- Target release: `[W1 December/ yyyy-MM-dd]`  

Label suggestion:  
- `type:medium-change` `area:account.move` `priority:medium`

---

### 5️⃣ RISKS (OPTIONAL, ONLY IF EXIST)

- [.] None (purely cosmetic / very low risk)  
- [ ] Minor risk → explain:

`Risk:` None  
`Mitigation:` None

---

### 6️⃣ CHECKS

- [ ] Requirements confirmed with requester  
- [ ] No DB / money / stock impact  
- [ ] No new integration needed  
- [ ] QA scope understood (which screen to test)

---

### 7️⃣ APPROVAL (TICK IN COMMENTS)

- Dev Lead: `@andrewidya` → ✅ / ❌  
- QA Lead: `@hastbro99` → ✅ / ❌  
- PM/PO: `@ikhsanmuhn` → ✅
```