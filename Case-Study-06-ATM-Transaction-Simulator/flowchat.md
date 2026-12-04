# ATM Transaction Simulator – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[Set balance = 10000]
    B --> C[/Display ATM Menu/]
    C --> D[/Enter Choice/]

    D --> E{Choice == 1?}
    E -- Yes --> F[/Display Current Balance/]
    F --> C

    E -- No --> G{Choice == 2?}
    G -- Yes --> H[/Enter Deposit Amount/]
    H --> I{Amount > 0?}
    I -- Yes --> J[Add Amount to Balance]
    J --> K[/Display Deposit Successful and Updated Balance/]
    K --> C
    I -- No --> L[/Display Invalid Deposit Amount/]
    L --> C

    G -- No --> M{Choice == 3?}
    M -- Yes --> N[/Enter Withdrawal Amount/]
    N --> O{Amount > 0 and Amount <= Balance?}
    O -- Yes --> P[Subtract Amount from Balance]
    P --> Q[/Display Withdrawal Successful and Updated Balance/]
    Q --> C

    O -- No --> R{Amount <= 0?}
    R -- Yes --> S[/Display Invalid Withdrawal Amount/]
    R -- No --> T[/Display Insufficient Balance/]
    S --> C
    T --> C

    M -- No --> U{Choice == 4?}
    U -- Yes --> V[/Display Thank You/]
    V --> W([END])
    U -- No --> X[/Display Invalid Choice/]
    X --> C