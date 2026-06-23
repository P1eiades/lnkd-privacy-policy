# Privacy Policy — LNKD

**Last updated:** 2026-06-23

LNKD is a personal automation tool operated solely by its developer to manage their own LinkedIn content. It is not a public product, has no other users, and does not collect data about any third party other than the publicly available news content it processes.

## What This Application Does

LNKD connects to LinkedIn via OAuth 2.0 to read basic profile information and to publish posts on behalf of the authenticated LinkedIn member, only after that member has manually approved each post.

## Data Collected and Stored

- **LinkedIn profile data** — name, email, and profile identifier (via OpenID Connect), used only to identify the authenticated account and to author posts.
- **OAuth tokens** — access and refresh tokens issued by LinkedIn, stored to maintain the connection between authorizations.
- **Draft and post content** — text generated for LinkedIn posts, together with publicly available news headlines and snippets used as source material.
- **Engagement metrics** — likes, comments, shares, and impressions on published posts, used only for the operator's own content performance tracking.

All of the above is stored in a local database under the sole control of the operator. Nothing is hosted on shared infrastructure, and nothing is sold, rented, or shared for advertising or marketing purposes.

## Third-Party Services

To function, this application sends limited data to the following third-party services, each governed by its own privacy policy:

- **Anthropic (Claude API)** — receives public news article titles and snippets to generate draft post text.
- **SendGrid** — receives draft content to deliver email notifications to the operator.
- **NewsAPI and Reddit's API** — queried to retrieve publicly available news content; no personal data is sent beyond standard API request metadata.
- **LinkedIn** — receives OAuth-authorized requests to read profile information and to publish posts.

## Data Retention and Deletion

Data is retained locally for as long as the operator continues running the application. The operator may delete all stored data at any time by removing the local database file. LinkedIn account access can be revoked at any time from LinkedIn's own Settings & Privacy page.

## Contact

This application is operated for personal use. Questions about this policy can be directed to rimmemat@gmail.com.
