# Lartos Djimtolngar Delphine — Portfolio

A standalone, responsive portfolio for a Junior Network Engineer based in Kigali City, Rwanda. The design combines an infrastructure-blueprint visual system with restrained technical typography and a CSS network topology.

## Preview locally

Open `index.html` directly in a browser, or run a local server:

```powershell
cd "C:\Users\Delphine\Desktop\portfolio\English portfolio"
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- Semantic, accessible page structure and skip link
- Responsive desktop and mobile layouts
- Accessible expandable mobile navigation
- Active-section navigation updates while scrolling
- Scroll reveal interactions with reduced-motion support
- CSS-animated network topology with no external image dependencies
- Direct CV download through `assets/cv.pdf`
- Print-friendly resume link

## Project structure

```text
English portfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    └── cv.pdf
```

## Customization

All visible content is in `index.html`. Theme colors and layout variables are at the top of `styles.css` in `:root`. Navigation behavior and scroll reveals are in `script.js`.

Before publishing, replace `assets/cv.pdf` with an updated PDF if the CV changes. Keep the filename unchanged unless the links in `index.html` are also updated.

## Deployment

Upload all files and the `assets` folder to the same directory on any static host, such as GitHub Pages, Netlify, or an ordinary web server. For example, GitHub Pages can serve this project directly from the repository root or a `/docs` folder.

No build step or package installation is required. Ensure `assets/cv.pdf` remains in the `assets` directory and that the host preserves PDF file downloads.

## Live website

The portfolio is published at:

**https://netlartos.github.io/English-Portfolio/**

Every push to the `main` branch automatically redeploys it through the GitHub Actions workflow in `.github/workflows/deploy.yml`.
