# Kronos Solutions Group — standalone website

## Open and preview in Visual Studio Code

1. Extract the ZIP to a folder on your computer.
2. In Visual Studio Code, choose **File → Open Folder** and select the extracted folder.
3. Double-click `index.html` in your file manager to preview directly in a browser. All four pages work without a server.
4. Alternatively, install the optional **Live Server** VS Code extension, right-click `index.html`, and choose **Open with Live Server** for automatic refresh while editing.
5. If Python is installed, run `python -m http.server 8000` from this folder and open `http://localhost:8000`.

## Files

- `index.html` — home
- `about.html` — company background, values and commitments
- `services.html` — all seven service divisions and expandable infrastructure detail
- `contact.html` — telephone and email links
- `css/style.css` — all styling, responsive layouts and design tokens
- `js/script.js` — mobile menu, Escape-key handling and copyright year
- `assets/images/` — locally included company artwork and illustrative photographs
- `assets/icons/favicon.png` — browser icon derived from the supplied artwork
- `assets/fonts/` — reserved for any future licensed local font files; the website currently uses system fonts

## Editing

Edit page text directly in the HTML files. Header and footer appear in every page so the site works when opened directly; update each copy when changing navigation or contact information.
Change the design tokens at the top of `css/style.css` to change colours. The lime accent is a proposed website accent, not a verified official brand colour. Fonts are system fonts, so no font download or licence is needed.
Replace images in `assets/images/` using the same filenames, or update their paths in the HTML. Preserve the `width` and `height` attributes and adapt them to the new image proportions.
The supplied logo is a screenshot, not vector artwork. Replace it with an original logo asset when available. The header also uses a text wordmark for clarity at small sizes.

## Contact and dependencies

The website uses **no frameworks, packages, third-party scripts, login, database or backend**. It does not depend on Lovable. Every delivered image is local; no CDN is required. Internet access is not required to view the pages.
`tel:` links open a supported phone/calling application. `mailto:` links open the visitor’s email application. A configured calling/email application is required; the website itself does not send messages. No contact form or submission service is installed.
If you later add a contact form, you must connect a real submission service or your own backend, configure the receiving mailbox and test delivery. Do not display a success message until submission is confirmed.

## Content and launch checks

Company text is adapted from the supplied summary of the 2024 Kronos company profile. The phone and email addresses were confirmed current by the project owner. Claims and credentials are not independently verified.
The two photographs are AI-generated illustrative visuals, not evidence of actual Kronos projects. Visible image labels and a footer disclosure identify this. The uploaded crowned-lion artwork is client-supplied; confirm permission to use the artwork.
No physical office address, map coordinates, social accounts, project portfolio, testimonials or client logos were supplied, so none are invented.
Before public launch, obtain client approval of copy and design, replace the screenshot logo if possible, and test the telephone/email links on the intended devices. Add an office address/map only when verified.
For search visibility, this package has unique page titles, descriptions, semantic headings and social metadata. Once a final domain is selected, add canonical URLs and a domain-specific sitemap if desired. Deploy the contents of this folder to any static web host using HTTPS.

## Checks performed

Desktop and mobile page navigation, mobile-menu toggle and Escape handling, telephone/email destinations, image loading, and mobile horizontal overflow were checked in Chromium. The local-file copy was also checked without external image or script dependencies. Actual phone calls and email delivery were not initiated. Safari, Firefox and assistive-technology testing were not performed.
