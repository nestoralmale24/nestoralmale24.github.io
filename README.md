# Néstor Almalé · Portfolio

AI-Solutions Software Developer at Hiberus. Java & Spring Boot, Python and generative AI applied to modernizing legacy systems into microservices.

**🌐 https://nestoralmale24.github.io**

## Highlights

- Scroll-driven hero: a monolith splitting into microservices
- Interactive 3D neural network to explore what I do
- Experience, education, tech stack and certifications, including the Claude Partner Badge – Claude Code

---
## Editing content

All the text, sections and certifications live in `content.json`, and `index.html` draws the page from it.

- **Admin panel:** open `/admin` (or go straight to [app.pagescms.org](https://app.pagescms.org)) and sign in with GitHub. The form is defined in `.pages.yml`. Each save is a commit to `main`, and GitHub Pages republishes the site in 1–2 minutes.
- **Local preview:** the page loads `content.json` with `fetch`, so serve the folder instead of opening the file: `python -m http.server` and open http://localhost:8000.
