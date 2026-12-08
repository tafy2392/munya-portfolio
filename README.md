# Munya Portfolio

This repository contains a minimalist Hugo portfolio starter for a personal career site.

## Features

- Simple, strong portfolio layout
- Home, About, Projects, and Contact pages
- Responsive styling for desktop and mobile
- Ready to customize with your own content and links

## Local setup

1. Install Hugo:
   ```bash
   brew install hugo
   ```
   Or follow the official instructions for your OS: https://gohugo.io/getting-started/installing/

2. Run the site locally:
   ```bash
   hugo server -D
   ```

3. Open the local preview in your browser, typically at:
   ```bash
   http://localhost:1313/
   ```

## Customize your portfolio

- Update your profile details in `hugo.toml`
- Change content in `content/_index.md`, `content/about.md`, and `content/contact.md`
- Add or edit project pages in `content/projects/`
- Adjust theme colors and layout in `static/css/styles.css`

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/hugo.yaml`.
It builds the site with Hugo and deploys it to GitHub Pages whenever changes are
pushed to `main`. You can also start a deployment from the Actions tab.

To enable publishing:

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push a change to `main` or run **Deploy Hugo site to GitHub Pages** from the
   **Actions** tab.

The published site will be available at
`https://tafy2392.github.io/munya-portfolio/`.

To build the production site locally:

```bash
hugo --gc --minify
```

## Suggested next steps

- Replace placeholder email, phone, LinkedIn, and GitHub information
- Add your real project case studies and resume
- Upload a profile image to a `static/` asset and link it in your content
