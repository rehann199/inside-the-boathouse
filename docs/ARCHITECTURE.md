# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Existing interface]
    L1[Recovered modules]
    L2[Data layer]
    L3[Preservation]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Build And Test]
```

## 2. Main flow

```mermaid
flowchart LR
    B[Compiled front end] --> R[Recovered modules]
    R --> D[Data layer]
    D --> A[Authentication]
    D --> F[Firestore and rules]
    L[Browser records] --> BK[Backup export]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Existing interface | The client's React single-page app |
| Recovered modules | Domain logic rebuilt as readable code |
| Data layer | Authentication and Firestore access |
| Preservation | Browser backup of local records |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Authentication, Firestore, Security rules |
| Build And Test | Node build scripts, Emulator test suite |
