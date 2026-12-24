# Hackathons by SamerTall

A curated public directory of worldwide, fully remote, open-registration hackathons. Production: https://hackathons.samertall.com.

## Deployment

Static application served by Vercel, deployed from the main branch of this repository. `public/index.html` is the responsive interface, and `public/catalog.json` is the current verified catalog. `/api/catalog` is rewritten to the JSON dataset. No public write API or private credentials are shipped. Cloudflare manages custom-domain DNS.

## Daily refresh

The owner-authorized daily ChatGPT task runs at 07:00 Asia/Amman. It verifies the current catalog, checks the named and newly discovered sources, removes closed or ineligible events, deduplicates and adds newly verified worldwide, fully online public hackathons. It commits the full validated JSON to `public/catalog.json` using the GitHub connection, then explicitly creates a Vercel production deployment from that commit. The task checks deployment status and verifies the published catalog. If discovery or a write fails, preserve the last good snapshot and report the gap. The site also filters expired listings in the browser.

The catalog has top-level `updatedAt` (UTC ISO timestamp) and `events` (array). See the existing data for field definitions. Preserve stable IDs for bookmarks. Only verified organizer details and official HTTPS links should be included. Prizes are numeric USD amounts only when disclosed in USD.
