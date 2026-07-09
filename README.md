# Praeploy Academic Website

This is a ready-to-upload Hugo academic portfolio for GitHub Pages.

## How to publish

1. Create a GitHub repository named `praeploy00.github.io`.
2. Upload all files in this folder to the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. Push to the `main` branch. The site will publish at:
   `https://praeploy00.github.io/`

## How to edit

- Homepage: `layouts/index.html`
- Research page: `content/research/_index.md`
- Projects: `content/projects/`
- Publications: `content/publications/_index.md`
- CV page: `content/cv/_index.md`
- Contact: `content/contact/_index.md`
- Style: `static/css/style.css`

## Add your CV PDF

Replace this placeholder file:

`static/files/Praeploy_Kongsurakan_CV.pdf`

with your latest CV using the same filename.

## Local preview

Install Hugo, then run:

```bash
hugo server
```

Open the local URL shown in the terminal.
