# Jose Photo Mounting Studio Website

A responsive, single-page website for **José Photo Mounting Studio** in Kiambu, Kenya. The site introduces the studio's photography services, cyber services, booking process, opening hours, contact details, and location.

## Features

- Responsive navigation with an accessible mobile menu
- Portrait, couples, family, fashion, cultural, and event photography sections
- Printing and photo-mounting service information
- Additional cyber and business services
- Three-step session process
- Google Forms booking link
- Click-to-call phone link
- Google Maps directions and listing links
- Smooth in-page navigation and automatic copyright year
- Mobile, tablet, and desktop layouts
- Reduced-motion support

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Font Awesome

No build tools or package installation are required.

## Project Structure

```text
.
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    ├── jose-brand-poster.jpg
    ├── jose-logo.png
    └── studio-interior.jpg
```

## Run Locally

### Option 1: Open directly

Open `index.html` in a modern browser.

### Option 2: Use a local server

From the project folder, run:

```powershell
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Deployment

The site can be hosted by any static web host.

For GitHub Pages:

1. Push the project to a GitHub repository.
2. Open **Settings > Pages**.
3. Set the deployment source to the repository's main branch.
4. Choose the root directory and save.

### Render security headers

The page includes a Content Security Policy (CSP) as a meta tag. For stronger protection, configure it as an HTTP response header in the Render Dashboard: open the static site, go to **Settings > Headers**, and add these headers for the path `/*`:

| Header | Value |
| --- | --- |
| `Content-Security-Policy` | `default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'none'; script-src 'self'; style-src 'self' https://fonts.googleapis.com https://cdnjs.cloudflare.com; font-src 'self' https://fonts.gstatic.com https://cdnjs.cloudflare.com; img-src 'self' data:; connect-src 'self'; form-action 'self'; upgrade-insecure-requests` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

Keep the CSP allowlist limited to services the site uses. If you add analytics or other third-party scripts, update the policy only for the specific origins they require.

## Customization

- Update page content and links in `index.html`.
- Update colors, typography, spacing, and responsive layouts in `styles.css`.
- Update the mobile menu behavior or footer year in `script.js`.
- Replace or add images in the `assets/` folder and update their `src` values in `index.html`.

## External Services

The website connects to:

- Google Forms for session bookings
- Google Maps for directions and the studio listing
- Google Fonts for DM Sans and Playfair Display
- Font Awesome for interface icons

An internet connection is needed to load the externally hosted fonts and icons.
