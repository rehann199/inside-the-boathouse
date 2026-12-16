# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Working from a compiled build

**Problem**
Only the built front end was available, which is not maintainable source.

**Engineering approach**
The bundle was taken apart into readable modules with a repeatable build script, keeping behaviour the same.

**Trade-offs**
Recovered code is not the original source and keeps some generated structure.

**Outcome**
The app can be changed and built again.

---

## 2. Not losing what users had entered

**Problem**
Records kept in a browser disappear if the storage behind the app changes.

**Engineering approach**
A backup page exports the locally held records before anything moves.

**Trade-offs**
The user has to run the backup in the browser that holds the data.

**Outcome**
Existing records can be carried across.

---

## 3. Access rules on the server

**Problem**
Role checks done only in the browser can be bypassed.

**Engineering approach**
Permissions are enforced by Firestore rules and exercised with rules tests on emulators.

**Trade-offs**
Rules and data model have to evolve together.

**Outcome**
Who can read and write is decided by the backend.
