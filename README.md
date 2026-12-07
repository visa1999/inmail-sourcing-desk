# InMail & Sourcing Desk

A lightweight workspace for turning a job description and candidate background into a tailored recruiting message and a search strategy.

![InMail & Sourcing Desk with a fictional company, Data Engineer role, job description and candidate profile](docs/inmail-workspace.jpg)

*The screenshot shows the standalone setup with fictional data. AI output is not simulated.*

## What was built

- **Role setup:** save company details, a sign-off, and multiple roles with job descriptions and links.
- **InMail drafter:** generate a subject and message, check character counts, copy, regenerate or shorten.
- **Sourcing insights:** suggest related titles, must-have and nice-to-have skills, companies to source from, and LinkedIn Boolean search strings.

## Try it

1. Open `index.html` in a modern browser. There is no install or build step.
2. Enter fictional company details, add a role, then paste a sample job description and candidate profile to explore the workspace.
3. To generate drafts or sourcing insights, run the app in a compatible Claude Artifact session. The static version saves setup and roles in the current browser, but it cannot call Claude.

**Stack:** HTML, CSS, vanilla JavaScript and the Claude Artifact runtime. The runtime uses `claude.use("sample")` for AI and `claude.use("db")` / `claude.use("user")` for account sync. To connect a standalone deployment to an AI API, replace `askJSON` with a call to your own backend; never put an API key in a public page.

## Data handling

Candidate text can be saved in the current browser. In a compatible Claude Artifact session, AI generation sends the candidate text and job description you provide to Claude. Use synthetic examples for demos; only enter real candidate or company data if you have permission to process it.
