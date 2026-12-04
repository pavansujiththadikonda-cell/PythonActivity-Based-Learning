# Student Grade Analyzer – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Input student name/]
    B --> C[/Input marks for five subjects/]
    C --> D[Calculate total marks]
    D --> E[Calculate average = total / 5]
    E --> F[/Display student name, total and average/]
    F --> G{Average >= 90?}

    G -- Yes --> H[Grade A]
    G -- No --> I{Average >= 80?}
    I -- Yes --> J[Grade B]
    I -- No --> K{Average >= 70?}
    K -- Yes --> L[Grade C]
    K -- No --> M{Average >= 60?}
    M -- Yes --> N[Grade D]
    M -- No --> O{Average >= 50?}
    O -- Yes --> P[Grade E]
    O -- No --> Q[Grade F]

    H --> R{Average >= 50?}
    J --> R
    L --> R
    N --> R
    P --> R
    Q --> R

    R -- Yes --> S[/Display Pass/]
    R -- No --> T[/Display Fail/]

    S --> U([END])
    T --> U