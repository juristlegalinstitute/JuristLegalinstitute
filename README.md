# Jurist Legal Institute website

This repository started without an application framework or existing site files. The current public site is implemented as a lightweight, responsive static HTML page at `index.html`, with no new framework or unconfigured backend introduced.

## Current functionality

- Responsive, accessible navigation and reduced-motion-aware reveal effects.
- Homepage sections for the Institute, legal services, academy, research, founder profile, chambers and consultation requests.
- Client-side filtering for learning areas and searchable research categories.
- Consultation form validation that prepares an email in the visitor's email application. It does **not** make or confirm a booking, and the page does not store form data.
- Verified profile and contact information only; no phone number, credentials or institutional affiliations have been invented.

## Image assets and backend scope

The founder portrait is stored at `images/Parvej Talukdar.jpeg` and used in the founder section. A source copy is also retained in `public/images/`.

No database, authentication provider, mail service, admin application, student-registration system or booking API is configured in the repository. The public page does not simulate those features or claim that a request was recorded. Those capabilities require real service credentials and server-side implementation before they can be enabled.

## Preview

Open `index.html` in a browser or publish the repository with a static hosting provider. Fonts load from Google Fonts; the page remains usable with system fonts if that service is unavailable.
