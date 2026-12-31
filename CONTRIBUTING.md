# Contributing

This list is no longer accepting outside contributions. It is maintained by the
repository owner only, and pull requests from external contributors are closed.

If you have a suggestion for a directory that should be added or removed, please
open an issue using the "Add a directory" template and the owner will decide
whether to include it.

## Adding a directory (owner only)

1. Pick the right category in `README.md` (API, MCP, general web, software/SaaS,
   blog, or developer platform).
2. Add one row to that table:

   ```
   | Name | example.com | 42 | D | One sentence on what it is good for. |
   ```

   - **URL**: the bare domain, or a path when the submission page is a subpath.
   - **DR**: an approximate Ahrefs-style Domain Rating. If you only know Moz DA,
     say so in the notes.
   - **Link**: `D` (dofollow), `N` (nofollow) or `?` (unknown or varies).
   - **Notes**: keep it short and factual. Say if it is paid, moderated, or
     possibly inactive.

## Rules

- One directory per pull request, or a few closely related ones.
- The site must be live and accept submissions (or be a clearly useful list).
- No link farms, private blog networks or auto-generated spam directories.
- No affiliate or referral links.
- If you find an entry is dead, paid-only, or now spammy, a PR that removes it is
  just as welcome.

## Checking link type

After a listing is live, inspect the link (browser dev tools, or a "nofollow
checker") and update the `Link` column if it differs from what is listed.

## Reporting

Open an issue using the "Add a directory" template if you would like someone
else to handle the submission.

## Style

- Markdown tables, one entry per row.
- Sentence case for notes.
- Keep descriptions specific: what the site is, who it is for, anything to know
  before submitting.
