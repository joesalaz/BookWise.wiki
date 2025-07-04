- All layout partials are in `views/layouts/`.
- Modal partials are in `views/partials/modals/`.
- Data is currently seeded; user input forms are planned.
- Do **not** commit SQLite database files; use migrations and seeders for structure and sample data.
- Follow MVC principles for backend code organization.
- Use clear, descriptive commit messages and keep code well-commented.
- Maintain consistent code style and formatting throughout the project.

### Naming Conventions

- **Files & Folders:** Use `kebab-case` (e.g., `user-profile.js`, `book-list.hbs`).
- **Variables & Functions:** Use `camelCase` (e.g., `userName`, `getBookList()`).
- **Classes & Models:** Use `PascalCase` (e.g., `UserController`, `BookModel`).
- **Constants:** Use `UPPER_SNAKE_CASE` (e.g., `MAX_BOOKS_PER_USER`).
- **Database Tables:** Use `snake_case` (e.g., `user_books`, `book_categories`).

### General Guidelines

- Write self-documenting code; use comments for complex logic.
- Keep functions and files focused and modular.
- Use environment variables for sensitive configuration.
- Keep third-party dependencies up to date.

---

### Commit Verification

To maintain project integrity, all commits are now GPG signed and verified. This practice was adopted after initial setup, so some early commits are unsigned. Going forward, verified commits are required for all contributions.