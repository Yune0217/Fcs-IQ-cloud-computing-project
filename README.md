# Family Cloud System-IQ (FCS-IQ)

FCS-IQ is a front-end prototype for a centralized family information portal. It includes pages for family data collection, document uploads, an inbox for government requests, news, account creation, and a data vault.

The project uses plain HTML, CSS, and JavaScript, with Supabase Storage and a Supabase database for family records and uploaded documents.

## Features

- Family information registration form
- Dynamic family-member, passport, and driving-license fields
- Upload of ration cards, marriage contracts, residence cards, and house deeds
- Supabase-backed family record storage
- Data vault for viewing uploaded records
- Inbox page for simulated government requests
- Responsive, custom-styled interface

## Pages

| Page | Description |
| --- | --- |
| `index.html` | Main landing page and vault password entry |
| `form.html` | Family data and document upload form |
| `vault.html` | Displays records and uploaded document links |
| `login.html` | Account registration interface |
| `inbox.html` | Government and public-service requests |
| `news.html` | News and announcements page |

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Supabase JavaScript SDK
- Supabase Storage
- Supabase Postgres database

## Run Locally

The project can be served as static files.

### Prerequisites

- A modern web browser
- Python 3 or another static-file web server
- A Supabase project for the storage and database features

### Start the site

From the repository root:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## Supabase Configuration

The upload and vault pages expect a Supabase project with:

- A public storage bucket named `identity_files`
- A table named `family_records`
- Anonymous access policies that permit the intended insert and select operations

The `family_records` table currently uses these fields:

| Field | Purpose |
| --- | --- |
| `full_name` | Full name entered in the upload form |
| `ration_card_url` | Public URL for the ration card |
| `marriage_url` | Public URL for the marriage contract |
| `residency_url` | Public URL for the residence card |
| `house_url` | Public URL for the house deed |
| `all_family_data` | JSON object containing passport and license data |

Supabase connection values are defined directly in `form.html` and `vault.html`. To use another Supabase project, replace the project URL and anonymous/public key in both pages.

> **Security notice:** `form.html` and `vault.html` currently contain an anonymous Supabase key. Only a public, locked-down Supabase key should be used in a browser. Configure storage and table Row Level Security (RLS) before handling real personal data.

## Demo Access

The vault link on `index.html` uses a client-side password check. The demo password is currently `12345`.

This password is not authentication and does not protect Supabase data. Replace it with Supabase Auth or a secure backend before deploying the project.

## Project Structure

```text
.
├── index.html       # Landing page
├── form.html        # Family data upload form
├── vault.html       # Data retrieval and document links
├── login.html       # Registration interface
├── inbox.html       # Government request inbox
├── news.html        # News page
├── style.css        # Shared styles
├── script.js        # Reserved JavaScript file
├── Dynamic.php      # Reserved PHP file
└── Media/           # Images and icons
```

`Dynamic.php` is currently empty, and account form submission is not implemented. The registration form does not create a real user account.

## Deployment

Because the main application is static, it can be deployed to a static hosting service such as GitHub Pages, Netlify, Vercel, or Firebase Hosting.

When deploying, ensure that the Supabase project URL, public key, storage bucket, table policies, and allowed origins are configured for the deployment domain.

## Privacy and Production Use

This repository is a UI prototype. It should not be used to collect or store real identity documents without a full security and privacy review. For production use, the project should add:

- Supabase Authentication
- Row Level Security policies
- Server-side authorization
- Private storage buckets
- Secure file validation and size limits
- Audit logging
- Data retention and deletion policies
- Encryption and consent handling
- Compliance with applicable Iraqi data-protection requirements

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
