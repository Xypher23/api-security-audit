# API Security Audit

A set of instructions that lets an AI coding assistant audit any API project against 12 API security rules. It works in any language or framework. The assistant reads your source code, configuration, and API specs, looks for evidence of each rule, and writes a report with a PASS, FAIL, or UNCLEAR verdict per rule.

The instructions are plain Markdown, so they work with Claude, Cursor, GitHub Copilot, Windsurf, Aider, Cline, Continue, and other AI coding tools.

## The 12 rules

1. **Authenticate every call:** every endpoint that isn't deliberately public requires a verified identity.
2. **Check object access:** users can only reach objects they own or are allowed to access.
3. **Rate limit:** sensitive endpoints like login and password reset have request limits.
4. **Validate input:** request data is checked against a schema or explicit rules before use.
5. **HTTPS only:** plain HTTP is refused or redirected, and tokens never travel unencrypted.
6. **Short-lived tokens:** access tokens expire quickly, and sessions are revocable.
7. **Least privilege keys:** keys, service accounts, and database users have only the access they need.
8. **No secrets in URLs:** tokens and keys go in headers or bodies, never in query strings.
9. **Log auth failures:** failed logins and denials are logged without logging secrets.
10. **Version your API:** routes carry a version, and breaking changes ship under a new one.
11. **Limit response data:** responses return only the fields the caller needs.
12. **Inventory endpoints:** a complete, documented list of routes exists, and unused ones are flagged.

## What's in this repository

- `SKILL.md`: the full audit instructions. This is the file your AI tool reads.
- `README.md`: this file, for people.

## Setup by tool

Each tool loads instructions from a different place. Copy `SKILL.md` into the location your tool uses. Tool locations change over time, so check the tool's documentation if a path doesn't work.

**Claude Code:** place the folder in `~/.claude/skills/api-security-audit/` for all projects, or `.claude/skills/api-security-audit/` inside one project. Claude loads it automatically when you ask about API security.

**Cursor:** copy `SKILL.md` to `.cursor/rules/api-security-audit.mdc`. Add a `description` line at the top so Cursor knows when to apply it, or reference the rule in chat with `@api-security-audit`.

**GitHub Copilot:** append the contents of `SKILL.md` to `.github/copilot-instructions.md` in your repository.

**Windsurf:** copy `SKILL.md` to `.windsurf/rules/api-security-audit.md`.

**Cline:** copy `SKILL.md` to `.clinerules/api-security-audit.md`.

**Continue:** copy `SKILL.md` to `.continue/rules/api-security-audit.md`.

**Aider:** copy `SKILL.md` to `CONVENTIONS.md`, or run `aider --read SKILL.md`.

**Other tools:** if your tool supports custom instructions, project rules, or a system prompt, paste the contents of `SKILL.md` there. If it doesn't, attach the file to your chat.

## Using it

Open your API project in your AI tool and ask for an audit. For example:

- "Audit this API against the 12 API security rules."
- "Check whether my API follows API security best practices."
- "Review the security of the `services/orders` API."

The assistant surveys the project, builds a map of its endpoints, checks each rule, and saves a report named `api-security-report.md` in the project root. It also gives a short summary in chat listing the failing rules.

Agent-capable tools (Claude Code, Cursor agent mode, Copilot agent mode, Windsurf Cascade, Cline, and Aider) can read the whole project and produce a complete report. Chat-only tools can review code you paste in, but they can't scan the whole project, so their reports will be less complete.

## Reading the report

Each rule gets one of three verdicts:

- **PASS:** direct evidence the rule is implemented, with file and line references.
- **FAIL:** the rule is violated, or the control is clearly missing where it should be. Each finding includes a short fix.
- **UNCLEAR:** the control may exist outside the project, such as at a load balancer or in a gateway, or the evidence is ambiguous. The report says what would resolve it.

The report also includes the endpoint map and a list of open questions.

## What it does not do

- **It's a static review.** It reads code and config but doesn't prove how the API behaves at runtime.
- **It's read-only.** It suggests fixes and applies them only if you ask.
- **It doesn't test live endpoints** unless you explicitly request it and confirm you own the target.
- **It doesn't print secrets.** If it finds a real key or password, it reports the location and redacts the value.

## Tips for better results

- For a large monorepo, point the assistant at the API service directly.
- Include OpenAPI or other spec files if you have them. They make the inventory check (rule 12) more accurate.
- Tell the assistant where TLS, rate limiting, or gateway rules are configured if they live outside the repo.

## Limitations

The assistant infers controls from common patterns. A custom auth scheme or an unusual framework may produce UNCLEAR results where a human reviewer would find the answer quickly. Treat the report as a checklist to review, not a certificate of security.

## License

MIT. See `LICENSE`.
