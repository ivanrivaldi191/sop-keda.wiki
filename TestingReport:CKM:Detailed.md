- [[HOME]]
- [[Short|TestingReport:CKM:Short]]

### ✅ QA Test Summary (No Bugs Found)

**Feature / Issue:** #1234 – [Judul feature]  
**Tester:** [Nama]  
**Test Type:** [Functional / Regression / Smoke]  
**Test Date:** [yyyy-MM-dd]

---
### CHECKS

- [ ] Understood requirement Document
- [ ] QA scope understood
- [ ] I tested happy and unhappy flow

---

#### 1. Context & Environment
- Environment: [ERP1 / Staging / dll.]  
- Version / Build: [vX.Y.Z atau commit]  
- Company / DB: [Nama company jika multi-tenant]  
- User Roles used: [Employee / Manager / HC / Admin]

---

#### 2. Scope & Coverage
- Areas tested:
  - [Flow 1 – contoh: Create OT request]
  - [Flow 2 – contoh: Approve OT request]
  - [Flow 3 – contoh: OT appears in report X]

- Test cases:
  - Planned: **XX**
  - Executed: **XX**
  - Passed: **XX**
  - Failed/Blocked: **0**

Link Test Case / TM: [link ke file / sheet]

---

#### 3. Result
- All planned test cases **PASSED**  
- **No defects/bugs opened** for this feature  
- Exit status: **READY** for [UAT / deployment / next step]

---

#### 4. Notes & Evidence
- Notes (optional): [contoh: “Extra ad-hoc test untuk edge case A juga aman.”]  
- Evidence:
  - [Screenshot utama / video flow jika ada]


example
```bash
### ✅ QA Test Summary (1 Bugs Found)

**Feature / Issue:** #1234 – Product Create
**Tester:** Ricardo Kaka  
**Test Type:** Functional
**Test Date:** 2025-12-30

---
### CHECKS

- [x] Understood requirement Document
- [x] QA scope understood
- [x] I tested happy and unhappy flow

---

#### 1. Context & Environment
- Environment: Dev  
- Version / Build: commit qwe123zxc
- Company / DB: CKM | ckm_dev_db
- User Roles used: Employee and Manager

---

#### 2. Scope & Coverage
- Areas tested:
  - Create Product
  - Unicode Input
  - Product Detail
  - Product List

- Test cases:
  - Planned: **10**
  - Executed: **10**
  - Passed: **9**
  - Failed/Blocked: **1**

Link Test Case / TM: (Inventory)[https://www.testrail.com/blog/requirements-traceability-matrix/]

---

#### 3. Result
- 9 planned test cases **PASSED**  
- **1 defects/bugs opened** for this feature  
- Exit status: **ON HOLD** for UAT

---

#### 4. Notes & Evidence
- Notes (optional): 
  - Product creation fail when the input is on Unicode
- Evidence:
  - success1.jpg
  - success2.jpg
  - fail.jpg
```
