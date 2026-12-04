
# Attendance Recovery Computation – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Input total classes, attended classes, required percentage/]
    B --> C{Are inputs valid?}

    C -- No --> D[/Display Invalid Input/]
    D --> Z([END])

    C -- Yes --> E[Calculate current attendance percentage]
    E --> F{Current percentage >= Required percentage?}

    F -- Yes --> G[/Display Eligible/]
    G --> Y[/Display Thank you/]

    F -- No --> H[/Display Not Eligible/]
    H --> I[Set additional_classes = 0]
    I --> J{Has required percentage been reached?}

    J -- No --> K[Increase additional_classes by 1]
    K --> J

    J -- Yes --> L[/Display minimum additional classes and total classes/]
    L --> Y
    Y --> Z
```

