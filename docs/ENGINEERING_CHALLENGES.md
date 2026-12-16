# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Access rules on the server

**Problem**
Role checks done only in the browser can be bypassed.

**Engineering approach**
Permissions are enforced by Firestore rules and exercised with rules tests on emulators.

**Trade-offs**
Rules and data model have to evolve together.

**Outcome**
Who can read and write is decided by the backend.

---

## 2. Entering results for a squad

**Problem**
Test results arrive for many athletes at once.

**Engineering approach**
The testing hub takes results one at a time or in bulk.

**Outcome**
A whole session can be recorded in one pass.

---

## 3. Keeping a copy of local records

**Problem**
Records kept only in a browser can be lost.

**Engineering approach**
A backup page exports the locally held records.

**Trade-offs**
The user has to run the backup in the browser that holds the data.

**Outcome**
Records can be kept and carried across.
