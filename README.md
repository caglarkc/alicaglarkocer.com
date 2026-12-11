# alicaglarkocer.com

Personal portfolio and project showcase website for Ali Çağlar Koçer, a computer engineer focused on backend systems and AI-powered products. Built as a zero-build static site using vanilla HTML, CSS, and JavaScript, and configured for deployment on Vercel.

## Features

- **Portfolio Landing Page (`index.html`)**: Introduces background and experience, provides expandable skill drawers across Backend Development, AI & Intelligent Systems, and Systems & Product, and features an interactive project carousel supporting drag, pointer, button, and keyboard navigation.
- **Project Case Studies (`projects/`)**: Dedicated product pages for **WatchTower** (`/projects/watchtower/`), **ClueSight** (`/projects/cluesight/`), and **Immense** (`/projects/immense/`), backed by shared styles and interaction logic (`projects/project.css`, `projects/project.js`).
- **Team Agenda Client (`calendar/`)**: Private (`noindex`) web client for the ACK Techs team agenda, consuming backend endpoints proxied via `/calendar/api/*`.
- **Account Scenario Prototypes (`ans/`)**: Static UI previews demonstrating personal/business account-switching flows (`/ans/scenario-a.html` and `/ans/scenario-b.html`).
- **Consent-Gated Analytics (`analytics-consent.js`)**: Cookie consent banner and floating preferences button that loads Google Analytics (`gtag.js`) only after explicit user opt-in and clears analytics cookies when revoked.
- **Routing & SEO (`vercel.json`, `robots.txt`, `sitemap.xml`)**: Configures Vercel rewrites, permanent legacy redirects (including `/projects/sentinel/` to `/projects/cluesight/` and `/ack-techs` to `https://ack-techs.com/`), and `Cache-Control: no-store` headers for `/calendar/api/*`.

## Tech Stack

- **Frontend**: HTML5, CSS3 (custom properties, responsive grid/flex layouts), Vanilla JavaScript (ES6+, `IntersectionObserver`, Pointer Events)
- **Typography**: Google Fonts (`Manrope`, `DM Mono`)
- **Hosting & Routing**: Vercel (`vercel.json`)

## Project Structure

```text
.
├── index.html                 # Main portfolio landing page
├── styles.css                 # Landing page styles and theme tokens
├── script.js                  # Scroll reveal, skill drawers, and project carousel
├── analytics-consent.js       # Consent-gated Google Analytics loader
├── vercel.json                # Rewrites, redirects, and cache headers
├── robots.txt                 # Crawler directives and sitemap reference
├── sitemap.xml                # Public site and project URLs
├── projects/
│   ├── project.css            # Shared styles for project detail pages
│   ├── project.js             # Shared scripts for project detail pages
│   ├── watchtower/index.html  # WatchTower (UEBA / local-first security)
│   ├── cluesight/index.html   # ClueSight (self-hosted AI observability)
│   └── immense/index.html     # Immense (fitness & coaching ecosystem)
├── calendar/                  # ACK Techs agenda frontend
├── ans/                       # Static account-switching UI prototypes
├── assets/                    # Hero portrait and project showcase visuals
├── profile-photos/            # Profile and team portraits
└── LICENSE                    # MIT License
```

## Local Development

No build step or package installation is required. Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser. Note that `/calendar/api/*` and `/cekilis/*` rewrites are handled by `vercel.json` in production and require Vercel CLI (`vercel dev`) or a matching reverse proxy locally.

## License

Licensed under the [MIT License](LICENSE).
