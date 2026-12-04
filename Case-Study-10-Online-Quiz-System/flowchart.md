# Online Quiz System – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[Create Questions, Options and Answers Lists]
    B --> C[Set Score = 0 and Index = 0]
    C --> D{Index < Number of Questions?}

    D -- Yes --> E[/Display Question and Options/]
    E --> F[/Enter User Answer/]
    F --> G{Answer is Correct?}

    G -- Yes --> H[Display Correct and Increase Score by 1]
    G -- No --> I[Display Incorrect]

    H --> J[Increase Index by 1]
    I --> J
    J --> D

    D -- No --> K[Calculate Wrong Answers]
    K --> L[/Display Quiz Results and Final Score/]
    L --> M{Score == 5?}

    M -- Yes --> N[/Display Excellent Grade/]
    M -- No --> O{Score >= 3?}

    O -- Yes --> P[/Display Good Grade/]
    O -- No --> Q[/Display Keep Practicing Grade/]

    N --> R([END])
    P --> R
    Q --> R
```