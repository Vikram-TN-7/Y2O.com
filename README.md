# Y2O Portfolio Wallet v2

## The file you edit
**`data.js` is the editable content module.** It holds the website title and description, creator details, all eight social profiles, their handles, links, logos, descriptions, SEO fields and tags, the About section, menu labels and copyright text.

- Leave unknown values as `NA`.
- To activate a Follow/Subscribe button, paste the full public URL in that platform's `url` field.
- For About, edit `paragraphs` and `facts`.
- Normally, do not edit `app.js` or `styles.css`.

## Files
- `index.html` — page structure and initial SEO metadata
- `styles.css` — design and responsive layout
- `data.js` — your editable data module
- `app.js` — interaction and display logic
- `favicon.svg` — small NA site icon

## Deploy to Netlify with GitHub
1. Extract this ZIP.
2. Upload the files inside the `na-portfolio-wallet-v2` folder to the root of a GitHub repository.
3. In Netlify, select **Add new site → Import an existing project**, connect the repository, and deploy.
4. Leave the build command blank; publish directory is `.` (repository root).
5. Edit `data.js` in GitHub and commit. Netlify normally redeploys automatically.

## SEO
1. After deployment, add the actual public URL to `site.url` in `data.js`.
2. Add accurate, useful profile names, bios, URLs and tags. Do not keyword-stuff.
3. Add the deployed site to Google Search Console and request indexing.
4. For best compatibility, update the static `<title>` and `<meta name="description">` in `index.html` when the final brand details are known. The site also updates metadata and Person/WebSite structured data from `data.js` when JavaScript runs.
5. Google indexing and ranking are never guaranteed; new sites may take time to appear.

## Privacy
This website is public. Do not add passwords, a home address, private phone numbers, school details or other sensitive information. Privacy Policy and other not-yet-built menu sections are placeholders.
