# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Web interface]
    L1[Domain logic]
    L2[Data layer]
    L3[Record backup]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Build And Test]
```

## 2. Main flow

```mermaid
flowchart LR
    W[React web app] --> D[Data layer]
    D --> A[Authentication]
    D --> F[Firestore and rules]
    L[Browser records] --> BK[Backup export]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Web interface | React single-page app |
| Domain logic | Testing, charts, calculators and standards |
| Data layer | Authentication and Firestore access |
| Record backup | Browser export of local records |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Authentication, Firestore, Security rules |
| Build And Test | Node build scripts, Emulator test suite |
