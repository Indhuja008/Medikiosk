MediKiosk - Frontend Only

Contents
--------
templates/ : HTML/Jinja templates used by the original Flask application.
static/    : CSS, JavaScript, and the logo asset referenced by the templates.
demo_ui/   : Separate demo UI HTML/CSS/JavaScript files.

Important
---------
1. This archive contains frontend files only. Python backend, database, AI services,
   API routes, and configuration have intentionally been excluded.
2. Most files under templates/ use Flask/Jinja syntax (for example {% extends %},
   {% block %}, and {{ ... }}). They are not standalone HTML pages and need the
   original Flask backend/routes to render correctly.
3. The demo_ui/index.html is a separate UI entry point. Its original references use
   /demo/app.css and /demo/app.js; when serving it independently, adjust those paths
   or configure your static server accordingly.
4. Frontend JavaScript may call backend API endpoints. Those functions will not work
   without the corresponding backend.
5. No frontend source files were intentionally rewritten; this is an extraction
   preserving the original directory structure.
