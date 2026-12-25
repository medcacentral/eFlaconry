# efalconry.com

The e-Falconry website: a general AI implementation company, with a landing page per type of customer.

- `/` home: who we help (government, small businesses, online businesses) and how we work
- `/government/` cities, counties and their departments
- `/small-business/` local businesses with small teams
- `/online-business/` stores and brands that sell online

Plain static HTML and one stylesheet (`assets/site.css`). No build step, no scripts, no external fonts.
`robots.txt`, `sitemap.xml` and `llms.txt` keep the site readable by search engines and AI agents;
add every new page to both `sitemap.xml` and `llms.txt`.

## Preview

    python3 -m http.server 8000

then open http://localhost:8000/.

## Publish

The folder is the site; upload it as-is to any static host. For Cloudflare Pages:

    npx wrangler pages deploy . --project-name efalconry

## Rules for the copy

- No AI provider or model names.
- No invented clients, testimonials, numbers or certifications. Add them only when they are real.
