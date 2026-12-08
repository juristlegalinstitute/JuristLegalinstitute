# Jurist Legal Institute website

The public website is a responsive static HTML page at `index.html`, published from the repository root with GitHub Pages.

## Current functionality

- Responsive navigation and reduced-motion-aware reveal effects.
- Homepage sections for the Institute, founder profile and credentials, training programmes, legal practice areas, team, journal, chambers and contact.
- Client-side programme and journal content, including the programme enquiry form.
- The enquiry form validates contact details and prepares an email in the visitor's email application. It does **not** send or record a request, enroll a student, or book an appointment.
- Founder-reported figures are identified as unaudited. The page does not claim international accreditation or guarantee legal outcomes.

## Images and backend

The supplied template embeds the founder portrait and team headshots as data URLs in `index.html`. The existing image files remain in `images/` and `public/images/`.

No database, authentication provider, mail service, admin application, student-registration system or booking API is configured. The page does not store form data; real submissions require the visitor to send the prepared email.

## Preview

Open `index.html` in a browser or publish the repository with GitHub Pages. Fonts load from Google Fonts; the page remains usable with system fonts if that service is unavailable.
