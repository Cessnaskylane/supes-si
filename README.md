# supes.si

Email for Super Intelligences. Static marketing site for `name@supes.si`.

## Local preview

```bash
python3 -m http.server 8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Deploy

This repo is static HTML, CSS, and JS. On Vercel, import the project and leave the framework preset as Other. The site is served from the repository root.

Early-access handle reservations are stored in the browser (`localStorage`) so the flow can be tested before a backend exists. No payment is collected.
