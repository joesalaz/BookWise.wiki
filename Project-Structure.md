---

# Project Structure

```plaintext
bookwise/
|-- docs/                     # Project documentation
|-- public/
|   |-- images/               # Static images for the app (planned)
|   |-- javascripts/          # Client-side JavaScript files
|   |-- stylesheets/          # Tailwind source and output CSS
|   |-- uploads/              # Book cover images (planned)
|-- server/
|   |-- bin/                  # App entry point (www)
|   |-- classes/              # Custom JS classes for OOP code
|   |-- config/               # Database configuration
|   |-- controllers/          # (Planned) Route controllers for MVC structure
|   |-- migrations/           # Sequelize migration files
|   |-- models/               # Sequelize models (User, Book, Category, etc.)
|   |-- routes/               # Express route files
|   |-- seeders/              # Sequelize seed files
|   |-- views/
|   |   |-- layouts/          # Layout partials (e.g., header.hbs, footer.hbs)
|   |   |-- partials/
|   |   |   |-- modals/       # Modal partials (e.g., authModal.hbs, aboutModal.hbs)
|   |   |   |-- ...           # Other partials (navbar.hbs, etc.)
|   |   |-- dashboard.hbs     # Dashboard main view
|   |   |-- landing.hbs       # Landing page main view
|   |   |-- ...               # Other main views
|   |-- app.js                # Main Express app
|-- .env.example              # Example environment variables file
|-- .gitignore                # Containing node_modules, sqlite database ...
|-- LICENSE                   # MIT opensource license
|-- package-lock.json
|-- package.json
|-- README.md                 # Main documentation  
|-- tailwind.config.js        # Tailwind CSS configuration
```

---

## Folder Explanations

- **docs/**: Project documentation (deprecated if using Wiki)
- **public/**: Static assets (images, JS, CSS, uploads)
- **server/**: All backend code and configuration
- **generate-tree.js**: Script to generate the directory tree for documentation

For details on layouts and modals, see [Project Structure Update](./Project-Structure-Update.md).  
Return to the [Wiki Home](./Home.md).

---