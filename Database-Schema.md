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