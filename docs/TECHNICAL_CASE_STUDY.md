# Technical Case Study: Inside the Boathouse

Recovery, Firebase backend integration and data preservation for an existing rowing performance web app. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Inside the Boathouse is a performance platform for rowing: coaches record testing results, compare athletes against squad standards and write development reviews. This case study covers only the engineering done to recover the code, connect a backend and preserve data.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Fidelity | Behaviour of the existing app is kept |
| Safety of data | Local records can be backed up |
| Access | Rules are enforced server side |
| Verification | Tested against emulators |


## 3. Architecture

The main parts, from the interface down: Existing interface; Recovered modules; Data layer; Preservation. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Working from a compiled build

Only the built front end was available, which is not maintainable source. So the bundle was taken apart into readable modules with a repeatable build script, keeping behaviour the same. Recovered code is not the original source and keeps some generated structure.

### Not losing what users had entered

Records kept in a browser disappear if the storage behind the app changes. So a backup page exports the locally held records before anything moves. The user has to run the backup in the browser that holds the data.

### Access rules on the server

Role checks done only in the browser can be bypassed. So permissions are enforced by Firestore rules and exercised with rules tests on emulators. Rules and data model have to evolve together.

## 5. Technology

| Layer | Technology |
|---|---|
| Interface | Existing React single-page app |
| Backend | Firebase Authentication, Cloud Firestore, security rules |
| Build | Node.js scripts with esbuild and Babel |
| Testing | `node --test`, Firebase rules unit testing, emulators |
