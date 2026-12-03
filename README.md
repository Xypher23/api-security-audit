# API Security Audit

A stack-agnostic skill that audits an API project against 12 API security rules. It reads source code, configuration, and API specs in any language or framework, looks for evidence of each rule, and writes a report with a pass, fail, or unclear verdict per rule.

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

## What's in this folder

- `SKILL.md`: the instructions Claude follows when it runs the audit.
- `README.md`: this file, for people.

## Installing

Add the `api-security-audit` folder to your Claude skills directory, or upload it through your Claude settings if your app supports custom skills. Claude then loads it automatically when you ask about API security.

## Using it

Open your API project and ask Claude to audit it. For example:

- "Audit this API against the 12 API security rules."
- "Check whether my API follows API security best practices."
- "Review the security of the `services/orders` API."

Claude will survey the project, build a map of its endpoints, check each rule, and save a report named `api-security-report.md` in the project root. It also gives you a short summary in chat with the failing rules.

## Reading the report

Each rule gets one of three verdicts:

- **PASS:** the project has direct evidence the rule is implemented, with file and line references.
- **FAIL:** the project violates the rule, or the control is clearly missing where it should be. Each finding includes a short fix.
- **UNCLEAR:** the control may exist outside the project, such as at a load balancer or in a gateway, or the evidence is ambiguous. The report says what would resolve it.

The report also includes the endpoint map and a list of open questions.

## What it does not do

- **It's a static review.** It reads code and config but doesn't prove how the API behaves at runtime.
- **It's read-only.** It doesn't change your code. It suggests fixes, and applies them only if you ask.
- **It doesn't test live endpoints** unless you explicitly request it and confirm you own the target.
- **It doesn't print secrets.** If it finds a real key or password, it reports the location and redacts the value.

## Tips for better results

- Point it at the API service directly if the repository is a large monorepo.
- Include OpenAPI or other spec files if you have them. They make the inventory check (rule 12) much more accurate.
- Tell it where TLS, rate limiting, or gateway rules are configured if they live outside the repo.

## Limitations

Claude infers controls from common patterns. A custom auth scheme or an unusual framework may produce UNCLEAR results where a human reviewer would find the answer quickly. Treat the report as a checklist to review, not a certificate of security.
