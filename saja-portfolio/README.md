# Saja Eqdaih — Software Engineering Portfolio

Bilingual professional portfolio built with React, Vite and Tailwind CSS. It includes an animated project showcase, detailed project galleries, responsive layouts, optional dark mode, a recruiter-friendly view, and a downloadable CV.

## Local development

Install Node.js 22, then open a terminal in this folder:

```bash
npm ci
npm run dev
```

To build and preview:

```bash
npm run build
npm run preview
```

## Deploy on Netlify using GitHub

1. Create a GitHub repository named `saja-portfolio`.
2. Upload the source files and folders from the root of this project (not the ZIP itself). Do not upload `node_modules` or `dist`.
3. In Netlify, import a project from GitHub and select the repository. The `netlify.toml` file provides the build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Deploy. Review the generated URL before sharing it with recruiters.
5. Future commits to the connected branch trigger a fresh deployment.

## Deploy immediately without GitHub

Build using `npm run build`, then visit https://app.netlify.com/drop and drag the generated `dist` folder into the drop area. The separately delivered ready-to-deploy ZIP already contains these built files. Extract its contents first.

## Update the portfolio

- Edit `public/portfolio.json` for project descriptions, URLs, images and contact details.
- Store screenshots in `public/projects/` and use paths starting with `/projects/`.
- Replace the CV PDF in `public/` when needed. The exported CV omits its previous private preview URL; add the final public Netlify URL when it is available.
- Edit the bilingual interface, skills and experience in `src/main.jsx`; styling and animations are in `src/styles.css`.
- Add new projects only when their information is confirmed. The portfolio works without a backend, API key or database.

## Privacy before publishing

The project includes the professional name, email, education, CV, and project images supplied for the portfolio. Review these and client project screenshot permissions before making a public repository or website. No account credentials, hidden deployment metadata, Git history, or API secrets are included.
