### Database Schema (Example)
```mermaid
erDiagram
    USER ||--o{ BOOK : owns
    USER {
      int id
      string name
      string lastName
      string username
      string email
      string password
    }
    BOOK {
      int id
      string title
      string author
      int categoryId
      int userId
    }
    CATEGORY {
      int id
      string name
    }
    CATEGORY ||--o{ BOOK : contains

    style USER fill:#fff,stroke:#1e40af,stroke-width:2px,color:#1e40af
    style BOOK fill:#fff,stroke:#1e40af,stroke-width:2px,color:#1e40af
    style CATEGORY fill:#fff,stroke:#1e40af,stroke-width:2px,color:#1e40af
```