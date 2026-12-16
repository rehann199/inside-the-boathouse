# Product Overview

## What it is

Inside the Boathouse is a performance platform for rowing: coaches record testing results, compare athletes against squad standards and write development reviews. This case study covers only the engineering done to recover the code, connect a backend and preserve data.

## Features

- **Recovered modules.** Readable modules reconstructed from a compiled front end.
- **Authentication.** Sign-in through Firebase Authentication.
- **Cloud data.** Records stored in Firestore behind server-enforced access rules.
- **Backup page.** A browser page that exports records held locally, so nothing is lost in the move.
- **Tests.** Automated checks for domain logic and access rules.

## Main flow

1. Compiled front end
2. Recovered modules
3. Backend integration
4. Emulator tests

## At a glance

| Item | Detail |
|---|---|
| Project | Engineering work on a client's existing web app for rowing coaching |
| Scope | Code recovery, Firebase backend integration and data preservation |
| Not included | The interface and product design existed before this work |
| The app covers | Athlete profiles, testing, performance charts, training calculators, development reviews and squad standards |
| Verification | Domain tests and security-rule tests against the Firebase emulators |
