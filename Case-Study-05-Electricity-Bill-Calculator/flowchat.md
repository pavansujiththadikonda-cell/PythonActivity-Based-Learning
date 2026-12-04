# Electricity Bill Calculator – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Input Customer Name/]
    B --> C[/Input Electricity Units/]
    C --> D{Units <= 100?}

    D -- Yes --> E[Bill = Units * 2]
    D -- No --> F{Units <= 200?}

    F -- Yes --> G[Bill = 200 + Units above 100 * 3]
    F -- No --> H{Units <= 300?}

    H -- Yes --> I[Bill = 500 + Units above 200 * 5]
    H -- No --> J[Bill = 1000 + Units above 300 * 7]

    E --> K[/Display Customer Name, Units and Bill/]
    G --> K
    I --> K
    J --> K

    K --> L([END])