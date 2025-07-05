Here’s an updated **Project Structure** section for your wiki and README, based on your **current structure** (from structure.txt) and following the style of your previous documentation:

---

# Project Structure

```plaintext
bookwise/
|-- public/
|   |-- classes/               # Reusable JS classes (ModalManager, Toggle)
|   |-- images/                # Static images for the app (planned)
|   |-- javascripts/           # Client-side JavaScript files
|   |-- stylesheets/           # Tailwind source and output CSS
|   |-- uploads/               # Book cover images (planned)
|-- server/
|   |-- app.js                 # Main Express app
|   |-- bin/
|   |   \-- www                # App entry point
|   |-- classes/               # Custom JS classes for OOP code
|   |-- config/
|   |   \-- config.json        # Database configuration
|   |-- controllers/
|   |   \-- authController.js  # Auth logic and email verification
|   |-- middleware/            # Custom Express middleware
|   |   |-- auth.js
|   |   \-- session.js
|   |-- migrations/            # Sequelize migration files
|   |-- models/                # Sequelize models (User, Book, Category, etc.)
|   |-- routes/                # Express route files
|   |   |-- auth.js
|   |   |-- book.js
|   |   |-- books.js
|   |   |-- dashboard.js
|   |   |-- index.js
|   |   \-- users.js
|   |-- seeders/               # Sequelize seed files
|   |-- test-smtp.js           # SMTP test script for email
|   \-- views/
|       |-- book.hbs
|       |-- books.hbs
|       |-- check-email.hbs
|       |-- dashboard.hbs
|       |-- error.hbs
|       |-- landing.hbs
|       |-- layouts/
|       |   \-- layout.hbs
|       \-- partials/
|           |-- modals/
|           |   |-- aboutModal.hbs
|           |   |-- authModal.hbs
|           |   \-- contactModal.hbs
|           \-- structure/
|               |-- footer-dashboard.hbs
|               |-- footer-landing.hbs
|               |-- header-dashboard.hbs
|               \-- header-landing.hbs
|-- .env.example               # Example environment variables file
|-- .gitignore                 # Node, DB, and other ignores
|-- generate-tree.js           # Script to generate this tree
|-- LICENSE                    # MIT opensource license
|-- package-lock.json
|-- package.json
|-- README.md                  # Main documentation  
|-- tailwind.config.js         # Tailwind CSS configuration
|-- .sequelizerc               # Sequelize config
\-- gpg-test.txt               # GPG test file
```

---

## Folder Explanations

- **public/**: Static assets (JS, CSS, images, uploads)
- **server/**: All backend code and configuration
- **server/views/partials/modals/**: Modal partials (auth, about, contact)
- **server/views/partials/structure/**: Header and footer partials for landing and dashboard
- **generate-tree.js**: Script to generate the directory tree for documentation

Return to the [Wiki Home](Home).

---
