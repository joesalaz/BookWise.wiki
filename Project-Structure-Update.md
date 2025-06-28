Absolutely! Here is the **Project Structure Update: Layouts and Modals** wiki page, ready to copy and paste, with a link back to Wiki Home at the bottom:

---

# Project Structure Update: Layouts and Modals

The project structure was updated for clarity and maintainability. The `views/layouts/` folder now contains the main layout file (`layout.hbs`) and layout partials (`header.hbs`, `footer.hbs`). A `modals/` folder was also created inside `views/partials/` to organize all modal partials.

```plaintext
server/views/
|-- layouts/
|   \-- layout.hbs
|-- partials/
|   |-- modals/
|   |   |-- aboutModal.hbs
|   |   |-- authModal.hbs
|   |   \-- contactModal.hbs
|   \-- structure/
|       |-- footer-dashboard.hbs
|       |-- footer-landing.hbs
|       \-- header.hbs
|-- book.hbs
|-- books.hbs
|-- dashboard.hbs
|-- error.hbs
|-- landing.hbs
```

---

## How to register and use layouts and partials in `app.js`

```js
const hbs = require('hbs');
const path = require('path');

// Register partials (for header, footer, modals, etc.)
hbs.registerPartials(path.join(__dirname, 'views', 'partials'));
hbs.registerPartials(path.join(__dirname, 'views', 'layouts'));

app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'hbs');

// Set the default layout to use views/layouts/layout.hbs
app.set('view options', { layout: 'layouts/layout' });
```

**Usage:**  
Your main layout file should be at `views/layouts/layout.hbs` and contain `{{{body}}}` where page content will be injected.  
In your views, you can include layout partials with `{{> header}}` and `{{> footer}}`, and modal partials with `{{> modals/aboutModal}}`.

---

Return to the [Wiki Home](Home).

---