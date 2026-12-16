<div align="center">

# Inside the Boathouse: rowing performance platform

**A rowing performance web app we created for athlete testing, squad standards and development reviews.**

### [Visit the platform: insidetheboathouse.com](https://insidetheboathouse.com)

**Web**<br/>
React · Firebase Authentication · Cloud Firestore · Node.js

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

</div>

---

## Project at a Glance

We created Inside the Boathouse, a performance platform for rowing coaches and athletes. Coaches manage athlete profiles, record test results one at a time or in bulk, compare performance on charts, set versioned squad standards and write development reviews, while athletes have their own locker room view. Accounts and data run on Firebase Authentication and Firestore with server-enforced security rules.

|  |  |
|---|---|
| **Project** | Rowing performance platform, created by us |
| **Users** | Coaches and athletes |
| **The app covers** | Athlete profiles, testing, performance charts, training calculators, development reviews and squad standards |
| **Verification** | Domain tests and security-rule tests against the Firebase emulators |


## Key Features

- **Coach home and athlete profiles.** One place to manage the squad, with a locker room view for athletes.
- **Testing hub.** Test results recorded one at a time or in bulk.
- **Performance analysis.** Charts, comparisons and a simulator.
- **Coaching tools.** Training calculators and development reviews.
- **Squad standards.** Versioned standards and head-coach administration.
- **Access and data.** Firebase Authentication and Firestore with server-enforced rules.
- **Record backup.** A browser page that exports records held locally.

## Engineering Highlights

### Access rules on the server
- **Problem:** role checks done only in the browser can be bypassed.
- **Approach:** permissions are enforced by Firestore rules and exercised with rules tests on emulators.
- **Outcome:** who can read and write is decided by the backend.

### Entering results for a squad
- **Problem:** test results arrive for many athletes at once.
- **Approach:** the testing hub takes results one at a time or in bulk.
- **Outcome:** a whole session can be recorded in one pass.

### Keeping a copy of local records
- **Problem:** records kept only in a browser can be lost.
- **Approach:** a backup page exports the locally held records.
- **Outcome:** records can be kept and carried across.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Inside the Boathouse system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    W[React web app] --> D[Data layer]
    D --> A[Authentication]
    D --> F[Firestore and rules]
    L[Browser records] --> BK[Backup export]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Interface | React single-page app |
| Backend | Firebase Authentication, Cloud Firestore, security rules |
| Build | Node.js scripts with esbuild and Babel |
| Testing | `node --test`, Firebase rules unit testing, emulators |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase of project work. It contains no source code; the project's code is private to its owners. See [RIGHTS.md](RIGHTS.md) for usage terms.
