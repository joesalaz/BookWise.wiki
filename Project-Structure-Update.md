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

## How layouts and partials are registered and used in app.js

> **Note:**  
> **You do not need to manually register Handlebars partials in app.js.**  
> All `.hbs` partials in the `views/partials/` directory (and its subdirectories) are automatically registered by a recursive function in app.js.  
> Simply add your new partial file to the appropriate folder, and it will be available for use in your templates.

**Layouts:**  
Your main layout file should be at `views/layouts/layout.hbs` and contain `{{{body}}}` where page content will be injected.  
You can specify the default layout in app.js with:
```js
app.set('view options', { layout: 'layouts/layout' });
```

**Usage:**  
- In your views, include layout partials with `{{> header}}` and `{{> footer}}`.
- Include modal partials with `{{> modals/aboutModal}}`, etc.

---

Return to the [Wiki Home](Home).

---