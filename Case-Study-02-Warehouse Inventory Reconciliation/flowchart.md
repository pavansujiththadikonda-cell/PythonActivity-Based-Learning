# Warehouse Inventory Reconciliation – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Input product name/]
    B --> C[/Input expected stock/]
    C --> D[/Input actual stock/]
    D --> E[Calculate difference = actual stock - expected stock]
    E --> F{Is difference == 0?}

    F -- Yes --> G[/Display Stock Matched/]
    F -- No --> H{Is difference > 0?}

    H -- Yes --> I[/Display Surplus Stock/]
    I --> J[/Display Extra Items/]

    H -- No --> K[/Display Stock Shortage/]
    K --> L[/Display Missing Items/]

    G --> Z([END])
    J --> Z
    L --> Z