<div align="center">

# Inside the Boathouse: backend and data preservation

**Recovery, Firebase backend integration and data preservation for an existing rowing performance web app.**

### [Client's platform: insidetheboathouse.com](https://insidetheboathouse.com)

**Web**<br/>
React · Firebase Authentication · Cloud Firestore · Node.js

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

</div>

---

## Project at a Glance

|  |  |
|---|---|
| **Project** | Engineering work on a client's existing web app for rowing coaching |
| **Scope** | Code recovery, Firebase backend integration and data preservation |
| **Not included** | The interface and product design existed before this work |
| **The app covers** | Athlete profiles, testing, performance charts, training calculators, development reviews and squad standards |
| **Verification** | Domain tests and security-rule tests against the Firebase emulators |


## Key Features

- **Recovered modules.** Readable modules reconstructed from a compiled front end.
- **Authentication.** Sign-in through Firebase Authentication.
- **Cloud data.** Records stored in Firestore behind server-enforced access rules.
- **Backup page.** A browser page that exports records held locally, so nothing is lost in the move.
- **Tests.** Automated checks for domain logic and access rules.

## Engineering Highlights

### Working from a compiled build
- **Problem:** only the built front end was available, which is not maintainable source.
- **Approach:** the bundle was taken apart into readable modules with a repeatable build script, keeping behaviour the same.
- **Outcome:** the app can be changed and built again.

### Not losing what users had entered
- **Problem:** records kept in a browser disappear if the storage behind the app changes.
- **Approach:** a backup page exports the locally held records before anything moves.
- **Outcome:** existing records can be carried across.

### Access rules on the server
- **Problem:** role checks done only in the browser can be bypassed.
- **Approach:** permissions are enforced by Firestore rules and exercised with rules tests on emulators.
- **Outcome:** who can read and write is decided by the backend.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Inside the Boathouse system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    B[Compiled front end] --> R[Recovered modules]
    R --> D[Data layer]
    D --> A[Authentication]
    D --> F[Firestore and rules]
    L[Browser records] --> BK[Backup export]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Interface | Existing React single-page app |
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
