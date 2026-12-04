# Simple Billing & Discount Calculator – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Input Customer Name/]
    B --> C[/Input Item Name/]
    C --> D[/Input Quantity/]
    D --> E[/Input Price per Item/]
    E --> F[Calculate Total = Quantity * Price]

    F --> G{Total >= 5000?}
    G -- Yes --> H[Discount = 20%]
    G -- No --> I{Total >= 3000?}

    I -- Yes --> J[Discount = 10%]
    I -- No --> K{Total >= 1000?}

    K -- Yes --> L[Discount = 5%]
    K -- No --> M[Discount = 0]

    H --> N[Calculate Final Amount]
    J --> N
    L --> N
    M --> N

    N --> O[/Display Billing Summary/]
    O --> P([END])