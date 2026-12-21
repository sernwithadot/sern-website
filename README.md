# SERN. / AONOe. — Personal Digital Space

A static, bilingual (English / Vietnamese) personal website with two switchable creative identities.

## Run locally

1. Extract the ZIP.
2. Open the `sern-website` folder in VS Code.
3. Open `index.html` in a browser, or use the Live Server extension.

No Node.js, package installation, build step, or backend is required.

## Identity switch

Use the SERN. / AONOe. switch in the top navigation. Each identity has its own copy, accent gradient, page title, and saved preference. The selected identity and language are remembered in the browser's local storage.

- SERN.: crimson / warm red accent; technology, video and everyday creative work.
- AONOe.: electric blue / violet accent; music production, sound and visual direction.

## Customize before publishing

Search in `index.html` for:
- `https://www.youtube.com/` — replace with the real SERN. and AONOe. channel / music links.
- `hello@example.com` — replace with a public contact email.

Edit text in `script.js` inside the `copy` object. Edit colors, spacing and motion in `styles.css`.

## Deploy for free with Cloudflare Pages

1. Create a GitHub repository named `sern-website`.
2. Upload the contents of this folder to the repository root (keep `index.html` at the root).
3. In Cloudflare Dashboard, open **Workers & Pages → Create application → Pages → Connect to Git**.
4. Select the repository.
5. Choose **None** as the framework preset.
6. Leave the build command empty. Set the build output directory to `.` (the repository root).
7. Deploy. Cloudflare will provide a `*.pages.dev` address.

Every push to the connected GitHub branch can trigger a new deployment.

## Accessibility and motion

The page includes keyboard-operable identity and language buttons, semantic navigation, responsive layouts, and a `prefers-reduced-motion` fallback.

## Notes

This is a static website. It does not include a database, CMS, analytics, or server-side contact form. The sample links and email must be replaced before publishing.
