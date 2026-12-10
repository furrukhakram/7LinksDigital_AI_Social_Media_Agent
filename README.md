# 7LinksDigital AI Social Media Agent

An n8n workflow project that helps 7LinksDigital prepare social-media content for human review, generate matching images, store those images in Google Drive, and maintain a content calendar in Google Sheets.

> **Current project scope:** content generation and preparation. Social-platform publishing is intentionally postponed. A row marked `Scheduled` in Google Sheets is a planning status; it does **not** publish a post automatically.

## What it does

1. Accepts a topic and the 7LinksDigital brand brief.
2. Uses Google Gemini to create separate LinkedIn, Instagram, and X captions.
3. Checks the X caption length before continuing.
4. Sends the generated captions to Gmail using **Send and Wait for Approval**.
5. Continues to image generation only when a human approves.
6. Generates one image per platform using the Pollinations image API.
7. Combines the three images and emails them with the captions.
8. Prepares three content-calendar records (one per platform).
9. Uploads the images to a Google Drive folder.
10. Uses the uploaded image links to update the matching Google Sheets rows by `Post ID`.


## Repository structure

```text
7LinksDigital_AI_Social_Media_Agent/
├── README.md
├── AGENTS.md
├── .gitignore
├── .env.example
├── Test_Results.md
├── workflow/
│   └── EXPORT_WORKFLOW_HERE.md
├── docs/
│   ├── architecture.md
│   ├── setup-and-run.md
│   ├── troubleshooting.md
│   ├── security.md
│   └── improvements.md
├── examples/
│   └── google-sheets-columns.csv
└── Screenshots/
    └── .gitkeep
```

The actual n8n workflow export is intentionally not fabricated or included. Export your tested workflow from n8n, sanitize it, then place it in `workflow/`.

## Requirements

- n8n / AutomateJoy (the project was built and tested in n8n 2.43.7 / AutomateJoy 1.0.67; your installation may differ).
- Google Gemini API access and a configured n8n Gemini credential.
- Gmail OAuth2 credential configured in n8n.
- Google Drive OAuth2 credential configured in n8n.
- Google Sheets OAuth2 credential configured in n8n.
- Pollinations API access/key, subject to the provider's current usage limits, credits, and terms.
- A Google spreadsheet and a Drive folder.

Do not put credential values in this repository. Configure them inside n8n's credential manager.

## Google Sheets setup

Create a spreadsheet named **7LinksDigital Social Media Calendar** and a worksheet tab. The actual tab name used in the working Append node was `content celender` (spelling as configured in the user's sheet). If you choose a different name, update both Google Sheets nodes consistently.

Recommended columns, in this order:

1. `Post ID`
2. `Topic`
3. `Platform`
4. `Caption`
5. `Scheduled Date`
6. `Scheduled Time`
7. `Image URL`
8. `Status`
9. `Created At`

See [`examples/google-sheets-columns.csv`](examples/google-sheets-columns.csv).

## Run the project

Follow [`docs/setup-and-run.md`](docs/setup-and-run.md) for setup and execution instructions.

## Human approval and scheduling behavior

- The Gmail approval node is a human checkpoint. The image-generation branch should only run after approval.
- The workflow creates three calendar records for each topic: LinkedIn, Instagram, and X.
- The current date logic documented during development used `2026-12-10` as the scheduled date and an empty scheduled time. Update the Code node if you want another date or time.
- `Status = Scheduled` is a calendar label only. It does not mean that n8n will publish the content at that time.
- Automated posting to LinkedIn, Instagram, and X is outside the current scope and was deliberately postponed.

## Difficulties encountered during development

The project log records the practical issues encountered, including Google OAuth/API setup, Google Sheets document/tab selection, binary image handling, Merge node conflicts, and preventing duplicate rows. See [`docs/troubleshooting.md`](docs/troubleshooting.md) and [`Test_Results.md`](Test_Results.md).

## Security: before pushing to GitHub

1. Never commit `.env`, API keys, OAuth client secrets, access tokens, refresh tokens, passwords, or private credential exports.
2. Keep API credentials in n8n Credentials, not in node text fields or hard-coded HTTP headers.
3. Before committing an n8n workflow JSON export, inspect it for secrets and private data. Replace secret literals with credential references or environment-variable expressions.
4. Do not upload screenshots that show keys, tokens, account email addresses, private URLs, or sensitive IDs.
5. Run a secret scan and inspect `git diff` before every push.
6. If a key was ever committed, deleting it from the latest file is not enough: revoke/rotate it and remove it from Git history.

See [`docs/security.md`](docs/security.md).

## Git and GitHub quick start

From the project folder:

```bash
git init
git add .
git status
git commit -m "Initial 7LinksDigital AI Social Media Agent project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/7LinksDigital_AI_Social_Media_Agent.git
git push -u origin main
```

Replace the remote URL with your own GitHub repository URL. If the repository already exists locally, do not run `git init` again; use `git status`, then add, commit, and push.

## Future improvements

See [`docs/improvements.md`](docs/improvements.md) for a prioritized roadmap: dynamic scheduling, retries, duplicate prevention, approval tracking, image quality checks, monitoring, and optional platform publishing after API/policy review.

## Project status

The core content-generation, approval, image-generation, image-email, Drive-upload, and Sheets-preparation steps were built and tested during the guided project. The final Sheets row-update step should be re-tested in the current n8n execution after confirming that Merge2 uses the correct clash-handling preference and that all three image URLs are populated.
