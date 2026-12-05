# InMail & Sourcing Desk

A single-page tool for recruiters and sourcers:

- **Setup** at the top: company name, company website, your name for the sign-off, and a list of roles (title + JD link + saved JD text).
- **InMail drafter**: paste a candidate's LinkedIn experience and get a personalized InMail (subject + message) that references their experience against the JD, includes the JD link and company website, and asks for a quick chat. Character counts against InMail limits (subject 200, message 1,900), copy buttons, regenerate, make shorter.
- **Sourcing insights**: best-fit, similar and adjacent job titles, must-have and nice-to-have skills, companies to source from, and ready-to-copy LinkedIn / Recruiter Boolean strings.

## How it runs

Open `index.html` in a modern browser. The project uses HTML, CSS and JavaScript with no build step.

It was built as a Claude artifact and uses the Claude artifact runtime (`claude.use("sample")` to ask Claude, `claude.use("db")` / `claude.use("user")` to save setup to your account). The AI and account-sync features require a compatible Claude Artifact session.

When hosted elsewhere (for example GitHub Pages), that runtime is not present:

- Setup, roles and JDs still work and are saved in the browser (localStorage).
- The **Draft InMail** and **Sourcing insights** buttons show a message that asking Claude is not available, because there is no Claude connection on a static site. To make them work outside Claude, you would replace the `askJSON` function with a call to your own backend that calls the Anthropic API (never put an API key in a public page).

## Data handling

The app starts with empty company and role fields. Candidate text can be saved in the current browser. In a compatible Claude Artifact session, the AI drafting feature sends the candidate text and job description you provide to Claude. Use synthetic examples for a public demo, and do not enter real candidate or company data unless you have permission to process it.
