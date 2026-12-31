# alimike97.github.io

Personal website, built with [Hugo](https://gohugo.io).

- Preview: `hugo server`, then open the address it prints.
- Text: edit the Markdown files in `content/`. Name, location and profile links are in `hugo.toml`.
- Photo: replace `static/images/photo.jpg` (square works best).
- CV: add `static/Ali_Mohaghegh_CV.pdf` and a "CV (PDF)" link appears.
- Publications: each paper is one heading with its authors and venue in `content/publications.md`.

Pushing to `main` builds and publishes the site through `.github/workflows/hugo.yml`. In the repository settings, Pages > Source must be set to "GitHub Actions".

Icons are from [Font Awesome Free](https://fontawesome.com) (CC BY 4.0). The layout follows the [AcademicPages](https://github.com/academicpages/academicpages.github.io) style.
