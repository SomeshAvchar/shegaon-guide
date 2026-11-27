SHEGAON EATS & STAYS — EXPANDED FRONTEND PACKAGE
================================================

WHAT CHANGED IN THIS VERSION
- Expanded local directory from 17 to 26 listings.
- Added hotels, cafes, restaurants, kachori shops, sweets and food outlets.
- Corrected T.R Sharma Shegaon Kachori phone number to +91 94221 82044.
- Updated Hotel Krushnakunj contact number using the property's published contact page.
- Added real public business/property photos where a matching photo could be identified.
- Marked images that are not confirmed venue photos, instead of pretending they are real.
- Added listing source notes in LISTING_VERIFICATION.txt.

OPEN
1. Extract ZIP.
2. Open folder in VS Code.
3. Run index.html with Live Server.
4. Click a listing's View details button for its detail page.

IMPORTANT
- The website frontend is not connected to an online database yet. Reviews, complaints, uploads and admin data are not centrally saved until backend setup.
- Public listing details can change. Confirm each phone/address with the business before publishing widely.
- Public photos are externally hosted by the source platforms. For long-term reliability and permission, replace them with owner-provided images.


See VERIFICATION_AND_PHOTO_STATUS.txt for current public-source cross-check notes, conflicts, and photo labels.

ADMIN PORTAL — DEMO MODE
- Click Admin in the website navigation or footer to open admin.html.
- Demo username: somesh
- Demo password: maddy0803
- Business owners can submit the form in the "Own a local business?" section.
- The admin portal can approve, reject or return requests to Pending.

IMPORTANT SECURITY / DATA LIMITATION
This ZIP currently uses browser localStorage and a demo-only client-side login so you can test the workflow immediately. Business requests are saved only in the same browser and device where the form is submitted; they will NOT automatically reach an admin using another device. The demo password is visible in the frontend source and is NOT safe for a public production deployment. Before going live, connect a server-side authentication system and a shared database (for example Supabase) with row-level security. Do not publish this demo login as a real security boundary.
