### Application Flow

```mermaid
flowchart TD
    A[User visits site] --> B[Landing Page]
    B --> C[Sign Up / Log In]
    C --> D[Dashboard]
    D --> E[View/Add/Edit Books]
    D --> F[Manage Categories]
style A fill:#1d4ed8,stroke:#1e40af,stroke-width:2px,color:#fff
    style B fill:#2563eb,stroke:#1e40af,stroke-width:2px,color:#fff
    style C fill:#3b82f6,stroke:#1e40af,stroke-width:2px,color:#fff
    style D fill:#60a5fa,stroke:#1e40af,stroke-width:2px,color:#fff
    style E fill:#93c5fd,stroke:#1e40af,stroke-width:2px,color:#222
    style F fill:#bfdbfe,stroke:#1e40af,stroke-width:2px,color:#222
```
 
### Component Overview

- **Express server** handles routing and API endpoints.
- **Handlebars** renders dynamic views.
- **Sequelize** manages database models and queries.
- **Tailwind CSS** provides styling.
- **Public folder** serves static assets (CSS, JS, images).
- **MVC structure** separates concerns for maintainability.

---

### Database Schema (Example)

```mermaid
erDiagram
    USER ||--o{ BOOK : owns
    USER {
      int id
      string username
      string password
    }
    BOOK {
      int id
      string title
      string author
      int categoryId
    }
    CATEGORY {
      int id
      string name
    }
    CATEGORY ||--o{ BOOK : contains

   
    style USER fill:#fff,stroke:#1e40af,stroke-width:2px,color:#1e40af
    style BOOK fill:#fff,stroke:#1e40af,stroke-width:2px, color:#1e40af
    style CATEGORY fill:#fff,stroke:#1e40af,stroke-width:2px,color:#1e40af
```