```markdown
# Setup & Installation

## 1. Clone the repository

```bash
git clone https://github.com/your-username/bookwise.git
cd bookwise
```

## 2. Install dependencies

```bash
npm install
```

## 3. Set up your database

- Configure your database in `server/config/config.json` (default is SQLite).
- Run migrations:

    ```bash
    npx sequelize-cli db:migrate
    ```

## 4. (Optional) Seed the database with demo data

```bash
npx sequelize-cli db:seed:all
```

## 5. Build Tailwind CSS

```bash
npx tailwindcss -i ./public/stylesheets/tailwind.css -o ./public/stylesheets/output.css --watch
```

## 6. Run the app

```bash
npm start
```

Visit [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables & Session Secret

This project uses environment variables for sensitive configuration.  
**A `.env.example` file is provided as a template.**

1. **Copy `.env.example` to `.env` in your project root:**
   - On Mac/Linux: `cp .env.example .env`
   - On Windows: Copy manually or use `copy .env.example .env` in Command Prompt.

2. **Edit your `.env` file and set a strong, random value for `SESSION_SECRET`:**
   ```
   SESSION_SECRET=your_super_secret_key
   ```

3. **Never commit your `.env` file to version control.**  
   Make sure `.env` is listed in your `.gitignore`.

**For deployment (e.g., Render):**  
Set `SESSION_SECRET` in your deployment platform’s environment variables dashboard.  
You do not need a `.env` file on the server.

---

**Tailwind CSS Note:**  
Tailwind CSS should be built locally before deployment. The generated `output.css` file is committed and used directly in production. There is no need to run Tailwind on Render or in production.

---

For more on environment variables, see [Environment Setup](./Environment-Setup.md).  
Return to the [Wiki Home](./Home.md).
```