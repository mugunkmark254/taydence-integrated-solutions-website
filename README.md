# Taydence Integrated Solutions — corporate website starter

A responsive, multi-page static website prepared for Taydence Integrated Solutions.

## Included pages
- Home
- About
- Technology & Digital Solutions
- Construction & Infrastructure
- Projects & Portfolio
- Procurement & Compliance
- Careers & Partnerships
- Contact

## Important before publishing
This is a website starter, not proof of company registration or certification. The company name, incorporation, contact channels, AGPO, NCA, e-GP and other credentials must be confirmed before publication. The portfolio page intentionally contains no invented projects. The contact form currently validates in the browser only; it does not send or store enquiries. Connect a real form backend or official company email before launch.

## Preview locally
Open `index.html` in a browser. For a more reliable local preview, run a simple static server from this folder:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Deploy to Cloudflare Pages
1. Create a GitHub repository and upload the contents of this folder (the HTML files and `assets` folder must be at the repository root).
2. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
3. Select the repository.
4. Framework preset: None. Build command: leave blank. Build output directory: `/` (or `.` if requested by the dashboard).
5. Deploy. Cloudflare will provide a temporary `pages.dev` address.
6. Test all pages and mobile layout. Connect a domain only after you own/control it.

## Brand
Working palette: navy `#101d33`, graphite `#182338`, silver `#cbd4df`, blue accent `#6f9bc9`.
Tagline: Built on trust. Driven by technology.
