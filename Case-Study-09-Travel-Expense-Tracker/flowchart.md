# Travel Expense Tracker – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[Create Empty Expenses and Categories Lists]
    B --> C[/Display Menu/]
    C --> D[/Enter Choice/]
    D --> E{Choice == 1?}

    E -- Yes --> F[/Enter Expense Category and Amount/]
    F --> G{Amount > 0?}
    G -- Yes --> H[Add Category and Amount to Lists]
    H --> I[/Display Expense Added Successfully/]
    I --> C
    G -- No --> J[/Display Valid Expense Amount Message/]
    J --> C

    E -- No --> K{Choice == 2?}
    K -- Yes --> L{Expenses List Empty?}
    L -- Yes --> M[/Display No Expenses Recorded/]
    M --> C
    L -- No --> N[/Display Expense List/]
    N --> O[Display Each Category and Amount]
    O --> C

    K -- No --> P{Choice == 3?}
    P -- Yes --> Q[Calculate Total = Sum of Expenses]
    Q --> R[/Display Total Expenses/]
    R --> C

    P -- No --> S{Choice == 4?}
    S -- Yes --> T[/Display Thank You Message/]
    T --> U([END])
    S -- No --> V[/Display Invalid Choice/]
    V --> C
```