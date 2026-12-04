# Employee Salary Calculator – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Enter Employee Name/]
    B --> C[/Enter Basic Salary/]
    C --> D[Calculate HRA = Basic Salary * 0.20]
    D --> E[Calculate DA = Basic Salary * 0.10]
    E --> F[Calculate Bonus = Basic Salary * 0.05]
    F --> G[Calculate Gross Salary]
    G --> H{Gross Salary >= 50000?}
    H -- Yes --> I[Calculate Tax = Gross Salary * 0.10]
    H -- No --> J[Calculate Tax = Gross Salary * 0.05]
    I --> K[Calculate Net Salary = Gross Salary - Tax]
    J --> K
    K --> L[/Display Salary Report/]
    L --> M([END])
```