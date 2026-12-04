# Library Book Management System – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[Create Empty Books List]
    B --> C[/Display Menu/]
    C --> D[/Enter Choice/]
    D --> E{Choice == 1?}

    E -- Yes --> F[/Enter Book Name/]
    F --> G[Add Book to List]
    G --> H[/Display Book Added Successfully/]
    H --> C

    E -- No --> I{Choice == 2?}
    I -- Yes --> J{Books List Empty?}
    J -- Yes --> K[/Display No Books Available/]
    K --> C
    J -- No --> L[/Display Available Books/]
    L --> M[For Each Book in List, Display Book]
    M --> C

    I -- No --> N{Choice == 3?}
    N -- Yes --> O[/Enter Book Name to Search/]
    O --> P{Book Exists in List?}
    P -- Yes --> Q[/Display Book Found/]
    Q --> C
    P -- No --> R[/Display Book Not Found/]
    R --> C

    N -- No --> S{Choice == 4?}
    S -- Yes --> T[/Display Thank You Message/]
    T --> U([END])
    S -- No --> V[/Display Invalid Choice/]
    V --> C
```