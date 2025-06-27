## Project Structure

```
bookwise/
|-- docs/                     # Project documentation
|-- public/
|   |-- stylesheets/          # Tailwind source and output CSS
|   |-- uploads/              # Book cover images (planned)
|   |-- javascripts/          # Client-side JavaScript files
|   |-- images/               # Static images for the app (planned)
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
|-- package.json
|-- README.md                 # Main documentation  
|-- tailwind.config.js        # Tailwind CSS configuration
|-- .env.example              # Example environment variables file
```