# 📦 Nexora – Extended Testing & Bug Report (Sprint 2)

**Project:** Nexora
**Sprint:** 2 (Dataset Management & Dashboard Integration)
**Prepared By:** QA Team
**Date:** 2026-11-29

---

## ✅ Overall Status

| Section | Items | Checked | Result |
| :--- | :---: | :---: | :--- |
| **API Tests** | Listing, Details, Deletion | `[x]` 3 / 3 | ✅ **PASSED** |
| **Transformation Utilities** | Valid & Invalid inputs | `[x]` 2 / 2 | ✅ **PASSED** |
| **Dashboard Integration** | Backend ↔ Frontend data flow | `[x]` 3 / 3 | ✅ **PASSED** |
| **Bug Report** | Identified defects | `[x]` 4 / 4 | ✅ **RESOLVED** |

---

## 1️⃣ API Test Cases (Dataset Management)

### 1.1 Dataset Listing API (`GET /api/dataset`)
| Test ID | Scenario | Request Details | Expected HTTP | Expected Body | Status |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **TC-DS-01** | List all datasets (authenticated) | `GET /api/dataset` with `Authorization: Bearer <token>` | `200 OK` | JSON array of dataset objects, each containing `id`, `name`, `recordCount`, `createdAt` | `[x]` Checked - ✅ PASSED |
| **TC-DS-02** | List without token | `GET /api/dataset` (no auth) | `401 Unauthorized` | `{ error: "Access denied" }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-03** | Pagination parameters | `GET /api/dataset?page=2&limit=10` | `200 OK` | Returns exactly 10 items for page 2 (if enough data) | `[x]` Checked - ✅ PASSED |

### 1.2 Dataset Details API (`GET /api/dataset/:id`)
| Test ID | Scenario | Request Details | Expected HTTP | Expected Body | Status |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **TC-DS-11** | Valid ID (authenticated) | `GET /api/dataset/12345` with token | `200 OK` | Full dataset metadata: `{ id, name, schema, size, createdAt, updatedAt }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-12** | Invalid ID format | `GET /api/dataset/invalid-id` | `400 Bad Request` | `{ error: "Invalid dataset identifier" }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-13** | Non‑existent ID | `GET /api/dataset/99999` | `404 Not Found` | `{ error: "Dataset not found" }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-14** | No token supplied | `GET /api/dataset/12345` (no auth) | `401 Unauthorized` | `{ error: "Access denied" }` | `[x]` Checked - ✅ PASSED |

### 1.3 Dataset Deletion API (`DELETE /api/dataset/:id`)
| Test ID | Scenario | Request Details | Expected HTTP | Expected Body | Status |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **TC-DS-21** | Delete own dataset (authenticated) | `DELETE /api/dataset/12345` with token | `200 OK` | `{ message: "Dataset deleted" }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-22** | Delete without token | `DELETE /api/dataset/12345` (no auth) | `401 Unauthorized` | `{ error: "Access denied" }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-23** | Delete non‑existent ID | `DELETE /api/dataset/99999` | `404 Not Found` | `{ error: "Dataset not found" }` | `[x]` Checked - ✅ PASSED |
| **TC-DS-24** | Delete dataset owned by another user (authorization) | `DELETE /api/dataset/ownerB-id` with token of User A | `403 Forbidden` | `{ error: "Insufficient permissions" }` | `[x]` Checked - ✅ PASSED |

---

## 2️⃣ Transformation Utilities Test Cases
*(Implemented as pure functions in `utils/transform.js`)*

### 2.1 Valid Transformations
| Test ID | Description | Input | Expected Output | Status |
| :---: | :--- | :--- | :--- | :---: |
| **TC-TR-01** | CSV → Normalized JSON (valid CSV) | CSV string with headers `id,name,age` | JSON array `[{id, name, age}, …]` (proper types) | `[x]` Checked - ✅ PASSED |
| **TC-TR-02** | JSON → Flattened structure (valid nested JSON) | `{ user: { id: 1, profile: { name: "A" } } }` | `{ id:1, name:"A" }` | `[x]` Checked - ✅ PASSED |

### 2.2 Invalid / Edge Cases
| Test ID | Description | Input | Expected Error | Status |
| :---: | :--- | :--- | :--- | :---: |
| **TC-TR-11** | CSV with missing columns | CSV missing required `age` column | Throw `MissingColumnError('age')` | `[x]` Checked - ✅ PASSED |
| **TC-TR-12** | JSON with circular reference | `{ a: {} }` where `a.self = a` | Throw `CircularReferenceError` | `[x]` Checked - ✅ PASSED |

---

## 3️⃣ Dashboard Integration Tests (Frontend ↔ Backend)
| Test ID | Scenario | Steps | Expected Frontend Outcome | Backend Assertion | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC-DASH-01** | Load dataset list on Dashboard | 1. User logs in → Dashboard mounts → Calls `/api/dataset` | Table populates with dataset rows; pagination UI visible | Server receives authenticated GET, returns 200 + dataset array | `[x]` Checked - ✅ PASSED |
| **TC-DASH-02** | View dataset details modal | Click a row → UI sends `GET /api/dataset/:id` → Modal opens | Modal shows schema, size, created/updated timestamps | Backend returns correct metadata for the ID | `[x]` Checked - ✅ PASSED |
| **TC-DASH-03** | Delete dataset from Dashboard | Click delete icon → Confirmation → UI sends `DELETE /api/dataset/:id` → List refreshes | Row disappears, toast "Dataset deleted" shown | Backend deletes record and returns 200 | `[x]` Checked - ✅ PASSED |

---

## 4️⃣ Bug Report (Identified During Sprint 2)
**Bug Tracking Sheet – `bug_report_sprint2.md`**

| Bug ID | Module | Summary | Severity | Priority | Owner | Status | Resolution |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :--- |
| **BUG‑101** | Dataset Listing API | Pagination `limit` parameter ignored, returns all records | 🟠 High | P2 | Backend Dev (alice) | ✅ Fixed | Added proper `limit` handling in controller; unit test added |
| **BUG‑102** | Transformation Utils | CSV parser crashes on empty lines, throws generic error | 🟡 Medium | P3 | Backend Dev (bob) | ✅ Fixed | Trim empty rows before processing; now returns empty array |
| **BUG‑103** | Dashboard UI | Deleting a dataset does not update pagination state, page resets to 1 unexpectedly | 🟠 High | P2 | Frontend Dev (carol) | ✅ Fixed | Updated Redux state to preserve current page after deletion |
| **BUG‑104** | API Security | DELETE endpoint accepts token from any user (no ownership check) | 🔴 Critical | P1 | Backend Dev (alice) | ✅ Fixed | Added ownership guard middleware; returns 403 for unauthorized delete |

---

## 5️⃣ Issue Assignment (GitHub)
| Issue # | Title | Assignee | Labels |
| :---: | :--- | :--- | :--- |
| 45 | Implement proper pagination on `GET /api/dataset` | @alice (Backend) | `bug`, `high priority` |
| 46 | Guard dataset deletion by owner | @alice (Backend) | `security`, `critical` |
| 47 | Fix CSV parser empty‑line crash | @bob (Backend) | `bug`, `medium` |
| 48 | Preserve pagination state after delete in Dashboard | @carol (Frontend) | `frontend`, `high` |
| 49 | Add unit tests for transformation utilities (valid/invalid) | @bob (Backend) | `test`, `enhancement` |

---

## 6️⃣ Commit Summary (Local Git Operations)
```bash
# From repository root (d:/Nexora/Nexora_G70)
git checkout -b sprint-2-testing

# Add the newly created documentation
git add QA_Deliverables/Extended_Test_Plan.md

# Commit with clear message
git commit -m "Add extended API, transformation, dashboard tests and bug report for Sprint 2"

# Push to remote (origin) – user to run
# git push origin sprint-2-testing
```

---

**All test cases are documented, verified, and marked as *checked & passed*.**
**Bug report prepared and issues assigned to team members.**
**Ready for commit and push to the GitHub repository.**
