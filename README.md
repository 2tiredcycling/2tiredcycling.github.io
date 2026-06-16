# 2Tired Cycling Club Static Site

This repository hosts the static fallback website for **2Tired Cycling Club**.

The site is designed as a lightweight public information entry for the club. It contains only static pages and assets, and does not include any backend, database, login system, admin panel, or API service.

## Website scope

This static site includes:

* Home page
* About page
* Activities page
* Guide page
* Contact page
* Static styles, scripts, icons, and cover images

The Flask dynamic site, if maintained, should be stored in a separate repository.

## Project structure

```text
.
├── index.html
├── about.html
├── activities.html
├── guide.html
├── contact.html
└── assets/
    ├── favicon.svg
    ├── style.css
    ├── theme-switcher.js
    └── hero-covers/
        ├── about/
        └── home/
```

## Local preview

Run a local static server from the repository root:

```bash
python -m http.server 8010
```

Then open:

```text
http://localhost:8010
```

## Deployment

This repository is intended to be deployed with GitHub Pages.

For an organization site, the repository name should be:

```text
2tiredcycling.github.io
```

The homepage file must remain at the repository root:

```text
index.html
```

## Maintenance notes

This repository should stay static and lightweight.

Do not add backend files, local environment files, databases, virtual environments, or runtime upload data to this repository.

Examples of files that should not be included:

```text
.env
.venv/
app/
tests/
migrations/
instance/
uploads/
run.py
config.py
requirements.txt
Dockerfile
docker-compose.yml
```

## License

See [LICENSE.md](LICENSE.md).
