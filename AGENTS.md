# Project Instructions for AI Coding/Documentation Agents

## Project identity
- Project: 7LinksDigital AI Social Media Agent
- Purpose: prepare social content and a content calendar for 7LinksDigital.
- Primary audience: small businesses, startups, local service providers, and entrepreneurs.

## Brand voice
- Professional, informative, friendly, and persuasive.
- Use simple English and practical information.
- Avoid unnecessary jargon.
- Encourage readers to contact 7LinksDigital, improve online visibility, or request a consultation.
- Never use unsupported claims such as:
  - "Guaranteed results"
  - "get rich quickly"
  - "100% guaranteed rankings"
  - "instant success"
- Do not invent statistics or present unverified claims as facts.

## Workflow conventions
- The topic input field is `topic`.
- Generated caption fields are `output.linkedin`, `output.instagram`, and `output.x`.
- Image binary fields used by the workflow are `linkedin_image`, `instagram_image`, and `x_image`.
- The content-calendar rows use the exact Google Sheets column names documented in README.md.
- Use `Post ID` as the unique matching key when updating existing rows.
- Keep the human approval checkpoint before image generation.
- Social-platform publishing is not currently in scope.

## Security rules
- Never add API keys, OAuth tokens, client secrets, passwords, or private credentials to source files.
- Never commit `.env` or credential exports.
- Treat workflow exports and screenshots as potentially sensitive; inspect before committing.
- Do not claim that a calendar entry automatically publishes a post.

## Change discipline
- Preserve the existing workflow and node logic unless the user asks for a change.
- Explain changes step by step for a beginner.
- Document tests honestly; distinguish tested behavior from planned behavior.
