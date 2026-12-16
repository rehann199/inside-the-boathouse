# Technical Case Study: Inside the Boathouse

A rowing performance web app we created for athlete testing, squad standards and development reviews. No source is reproduced; descriptions are deliberately high level.

## 1. Context

We created Inside the Boathouse, a performance platform for rowing coaches and athletes. Coaches manage athlete profiles, record test results one at a time or in bulk, compare performance on charts, set versioned squad standards and write development reviews, while athletes have their own locker room view. Accounts and data run on Firebase Authentication and Firestore with server-enforced security rules.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Coaching | Results can be entered one at a time or in bulk |
| Safety of data | Local records can be backed up |
| Access | Rules are enforced server side |
| Verification | Tested against emulators |


## 3. Architecture

The main parts, from the interface down: Web interface; Domain logic; Data layer; Record backup. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Access rules on the server

Role checks done only in the browser can be bypassed. So permissions are enforced by Firestore rules and exercised with rules tests on emulators. Rules and data model have to evolve together.

### Entering results for a squad

Test results arrive for many athletes at once. So the testing hub takes results one at a time or in bulk.

### Keeping a copy of local records

Records kept only in a browser can be lost. So a backup page exports the locally held records. The user has to run the backup in the browser that holds the data.

## 5. Technology

| Layer | Technology |
|---|---|
| Interface | React single-page app |
| Backend | Firebase Authentication, Cloud Firestore, security rules |
| Build | Node.js scripts with esbuild and Babel |
| Testing | `node --test`, Firebase rules unit testing, emulators |
