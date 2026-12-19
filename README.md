# EraMind Business Website Starter

## Upload from Android Chrome
Extract the ZIP, open your GitHub repository in Chrome (Desktop site), choose Add file → Upload files, then upload all root HTML files plus the complete `assets` folder. Keep the folder structure intact and commit to `main`.

## Configure public contact details
Edit `assets/config.js` and replace `REPLACE_WITH_BUSINESS_EMAIL` and `REPLACE_WITH_COUNTRY_CODE_AND_NUMBER` (digits only, include country code). These are public details only. Never add passwords, payment secrets, private tokens or database service-role keys.

## Current functionality and limitations
The website has responsive navigation and separate pages. The contact form prepares an email in the visitor's email app; it does not save enquiries to a database. Products are placeholders. `admin.html` is an implementation guide, not a protected dashboard. There is no live payment processing.

For a real admin dashboard, customer database, course enrolment and secure checkout, connect a backend such as Supabase (Auth + Row Level Security) and server-side payment integration. GitHub Pages is suitable for static previews, not the production hosting of a commercial online business / e-commerce transaction platform. Use commercial hosting that permits your intended business use.
