# Dijo Sebastian KJ & Mary Sandra Rebello — Wedding Invitation

A responsive, single-page wedding invitation website.

## Included
- Envelope-style opening interaction
- Groom's name displayed first
- Wedding countdown to 12 January 2027, 4:30 PM IST
- Ceremony and reception details from the supplied invitation
- Google Maps search link for the church
- WhatsApp sharing and calendar (.ics) download
- Optional original ambient tones generated in the browser after the visitor taps Play
- No backend, database, or paid service required

## Preview locally
Open `index.html` in a modern browser. Internet is needed to load the optional Google Fonts. All page functionality otherwise runs locally.

## Deploy free with Vercel
1. Extract this ZIP on your computer.
2. Create a GitHub account if you do not already have one.
3. Create a new GitHub repository, for example `dijo-mary-wedding`.
4. Upload `index.html` and `vercel.json` to the repository root and commit.
5. Sign in at https://vercel.com/ and choose **Add New → Project**.
6. Import the `dijo-mary-wedding` GitHub repository.
7. Keep Framework Preset as **Other**. No build command is needed; leave build/output settings at their defaults and deploy.
8. Vercel will provide a public `*.vercel.app` URL. Open it on a phone and test all buttons.
9. To use a custom domain, add it under the Vercel project's **Settings → Domains**.

## Important notes
- The Google Maps link searches for the church name and locality supplied in the invitation. Confirm the exact map pin before sharing widely.
- Background audio is a gentle synthesized ambient tone, not an attached recording. Browsers require a visitor gesture before audio can start.
- The supplied invitation does not include a map URL, couple photographs, or a separate reception time; none have been invented.
- Update `index.html` if you later want to add personal photographs, a verified map pin, or an exact reception time.
