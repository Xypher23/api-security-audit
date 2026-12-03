---
name: api-security-audit
description: Audit any API project (any language, framework, or hosting) against the 12 API security rules: authenticate every call, check object access, rate limit, validate input, HTTPS only, short-lived tokens, least privilege keys, no secrets in URLs, log auth failures, version your API, limit response data, and inventory endpoints. Use when the user asks to check, review, audit, or verify API security, or whether an API follows these rules. Produces a per-rule pass/fail/unclear report with evidence.
---

# API Security Audit (stack-agnostic)

This skill checks an API project against 12 rules. It works by reading the project's code, configuration, and API specs, then looking for evidence of each rule in whatever language or framework is present. It does not assume a stack.

## The 12 rules

1. **Authenticate every call.** Every endpoint, except ones that are deliberately public, requires a verified identity. No anonymous back doors.
2. **Check object access.** Authenticated users can only read or change objects they own or are allowed to access. The check uses the requester's identity, not just "is logged in."
3. **Rate limit.** Login, token, password reset, and other sensitive endpoints have request limits per client, IP, or account.
4. **Validate input.** Request bodies, params, headers, and query strings are checked against a schema or explicit rules before use. Unexpected fields are rejected or ignored.
5. **HTTPS only.** Plain HTTP is refused or redirected, HSTS or equivalent is set where relevant, and tokens are never sent over unencrypted transport.
6. **Short-lived tokens.** Access tokens expire quickly, and refresh or session lifetimes are bounded and revocable.
7. **Least privilege keys.** API keys, service accounts, and database users have the minimum scopes needed. Read-only credentials are used where writes are not needed.
8. **No secrets in URLs.** Tokens, keys, passwords, and session IDs go in headers or request bodies, never in query strings or path segments.
9. **Log auth failures.** Failed logins, token rejections, and authorization denials are logged with enough context to detect attacks, without logging the secrets themselves.
10. **Version your API.** Routes or headers carry a version, and breaking changes ship under a new version.
11. **Limit response data.** Responses return only the fields the caller needs. No full database rows, password hashes, internal IDs, or debug fields.
12. **Inventory endpoints.** A complete list of routes exists (code, spec, or gateway config), and unused or undocumented endpoints are flagged.

## Procedure

### Step 1: Discover the project

Do not assume a stack. Start by surveying the repository:

- List top-level files and directories. Look for manifests such as `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `*.csproj`, `Gemfile`, `composer.json`, `mix.exs`.
- Identify the framework from dependencies and imports. Route definitions are the most useful signal: Express/Koa/Fastify routes, Flask/FastAPI/Django URL confs, Spring controllers, ASP.NET controllers or minimal APIs, Rails routes, Laravel routes, Gin/Echo/chi handlers, Actix/Axum handlers, serverless handler files, GraphQL schemas, gRPC `.proto` files.
- Find API specs: `openapi.yaml/json`, `swagger.*`, `*.graphql`, `*.proto`, Postman collections, API gateway configs (Kong, AWS API Gateway/SAM/CDK/Terraform, Azure APIM, nginx, Traefik, Envoy).
- Find config and infrastructure: `.env.example`, config directories, Dockerfiles, docker-compose, Kubernetes manifests, Terraform, CI pipelines, reverse proxy configs.
- Record what you found in a short "Scope" section of the report: stack, entry points, spec files, and anything you could not find.

If the project has no discernible API surface, say so and stop. Do not guess.

### Step 2: Build the endpoint map

Before checking rules, list every route you can find: method, path, handler file and line, and whether it is authenticated. This map feeds rules 1, 2, 3, 10, and 12, so build it once and reuse it.

### Step 3: Check each rule

For each rule, look for the signals below. The signals are examples, not an exhaustive list; translate them to the language in front of you.

**1. Authenticate every call**
- Auth middleware or decorators applied globally, on routers, or per route (`app.use(auth)`, `@login_required`, `Depends(get_current_user)`, `[Authorize]`, `@PreAuthorize`, `before_action :authenticate`, `$this->middleware('auth')`).
- Global deny-by-default, with explicit allowlist for public routes. Global is stronger than per-route.
- Routes registered after or outside the auth middleware's scope.
- Verification of the token or session itself (signature check, expiry, issuer), not just presence of a header.

**2. Check object access**
- Queries scoped by the requester (`WHERE owner_id = currentUser.id`, `findOne({ _id, userId })`, row-level security policies).
- Ownership or permission checks after loading an object by ID (`if (doc.ownerId !== req.user.id) return 403`, policy objects, `can?` checks).
- Red flags: `findById(req.params.id)` followed directly by returning or modifying the result with no ownership check. These are classic IDOR/BOLA issues.
- Admin bypasses should be explicit and narrow.

**3. Rate limit**
- Limiter middleware or libraries (`express-rate-limit`, `rack-attack`, `slowapi`, `django-ratelimit`, `Bucket4j`, `AspNetCoreRateLimit`, `ratelimit` in gateway config, WAF rules).
- Limits applied to sensitive routes specifically: login, signup, password reset, OTP, token endpoints.
- Gateway or proxy-level limits in infrastructure config count as pass for the whole API, but say so.
- Limits keyed in a shared store (Redis, database) rather than per-process memory, when the app runs multiple instances. Note this as a concern if it is in-memory only.

**4. Validate input**
- Schema validation libraries or annotations (`zod`, `joi`, `yup`, `ajv`, `pydantic`, Marshmallow, Django forms/serializers, `class-validator`, Bean Validation `@Valid`, DataAnnotations, Rails strong parameters, Laravel `validate()`, Go struct validators, serde with validation).
- Typed request models that reject unknown fields.
- Path and query parameters converted to expected types before use.
- Red flags: raw `req.body` passed into database queries, string-concatenated SQL, unparsed input passed to shell or file system calls.

**5. HTTPS only**
- HTTP-to-HTTPS redirect, or HTTP listener removed, in app code, proxy, or gateway config.
- HSTS header set (`helmet`, `SecurityMiddleware`, `Strict-Transport-Security` in config).
- Secure cookie flags if cookies carry sessions.
- Hardcoded `http://` URLs for API calls, or `secure: false` in production config.
- Note that TLS is often terminated at a load balancer. If so, check that the load balancer config enforces it and mark the verdict as "pass (infrastructure)" with the file reference.

**6. Short-lived tokens**
- Token expiry set in JWT signing (`expiresIn`, `exp`, `ttl`), session timeout config, or identity provider config.
- Refresh token rotation and revocation.
- Red flags: no expiry, expiry measured in days or years for access tokens, tokens that never invalidate on logout or password change.
- Access token lifetime is the main signal. A refresh token of a few days or weeks can still pass if access tokens are short and refresh is revocable; state the values you found.

**7. Least privilege keys**
- Separate read and write credentials, or scoped API keys with permission lists.
- Database users with narrow grants in migration or setup scripts.
- Cloud IAM policies in Terraform/CloudFormation/CDK that use `"*"` actions or resources are a fail signal.
- Red flags: a single admin key used by all services, or `root`/`admin`/`sa` DB users in app config.

**8. No secrets in URLs**
- Search route definitions and client code for tokens or keys in query strings (`?token=`, `?api_key=`, `?access_token=`, `?password=`, `?key=`).
- Path parameters that carry secrets (`/reset/:token` is a common pattern; note it as a fail or a concern, since reset tokens in URLs end up in logs and referrers. Mark as "fail" if the token is long-lived or reusable, "unclear" if it is single-use and short-lived, and explain).
- Client code building URLs with secrets (`fetch(\`${url}?key=${apiKey}\`)`).
- Check the logger config too: URLs are often logged, so secrets in URLs leak there.

**9. Log auth failures**
- Logging calls in auth handlers, error handlers, or middleware on failed login, invalid token, and 401/403 responses.
- Logs include a request ID, IP or user identifier, and timestamp. Verify they do not include passwords or full tokens.
- Central logging or monitoring configured (CloudWatch, Datadog, Sentry, ELK, OpenTelemetry).
- Red flags: `catch` blocks in auth code that swallow errors silently, or logs that print the password or token.

**10. Version your API**
- Version in path (`/v1/`, `/api/v2/`), header (`Accept: application/vnd.x.v1+json`), or query.
- Versioned routers or modules in code.
- For GraphQL, gRPC, or event-based APIs, check the schema/package versioning instead. Mark as "unclear" if the convention is unfamiliar and explain.
- Red flags: unversioned routes with no deprecation plan, or multiple incompatible shapes served from the same path.

**11. Limit response data**
- Response DTOs, serializers, or projections that select specific fields (`select: 'name email'`, `.only()`, `fields=`, `SELECT col1, col2`).
- Red flags: returning ORM models or DB rows directly (`res.json(user)`, `return user` from a controller with no mapping), password or hash fields in responses, `toJSON()` that includes internal fields, stack traces in error responses in production config.
- Pagination limits on list endpoints (a related concern, reported here).

**12. Inventory endpoints**
- A spec file (OpenAPI, GraphQL schema, proto) that covers the routes found in Step 2. Compare the two: routes in code but missing from the spec are a fail; spec entries with no route are a fail too.
- Gateway or proxy config that lists routes.
- Dead or deprecated routes flagged for removal.
- If no spec exists, the inventory is the endpoint map from Step 2. Verdict is "fail" if the project has none documented, since the rule asks for an inventory; say what to generate.

### Step 4: Assign verdicts

Use exactly three verdicts:

- **PASS**: direct evidence in the project that the rule is implemented. Cite the file and line.
- **FAIL**: evidence that the rule is violated (a route with no auth, an ownership-free lookup, a secret in a URL), or a clear absence of the control in a place where it is required. Cite the file and line of the violation.
- **UNCLEAR**: the control might exist somewhere the project does not show (infrastructure outside the repo, a gateway not in source), or the evidence is ambiguous. Say exactly what would resolve it.

Rules for verdicts:

- Never PASS on absence of evidence. If you did not find the control, the answer is FAIL or UNCLEAR depending on whether the control would be expected in the code.
- A rule passes at project level only if it holds for all relevant endpoints. If 19 of 20 routes are checked and one is not, the verdict is FAIL with that route named.
- Do not invent line numbers. If you cite a location, open the file and confirm it.
- Infrastructure-enforced controls (TLS at the load balancer, WAF rate limits) are acceptable PASSes when the config is in the repo. If the config is outside the repo, use UNCLEAR.

### Step 5: Write the report

Save as `api-security-report.md` in the project root, or in the location the user asks for. Use this structure:

```
# API Security Audit

**Project:** <name or path>
**Date:** <date>
**Stack detected:** <languages, frameworks>
**Scope:** <files and directories reviewed; spec files found; anything not reviewed>

## Summary

| # | Rule | Verdict |
|---|------|---------|
| 1 | Authenticate every call | PASS / FAIL / UNCLEAR |
... (all 12)

**Result:** X pass, Y fail, Z unclear.

## Findings

### 1. Authenticate every call: FAIL
- `src/routes/admin.js:14`: `POST /admin/export` has no auth middleware.
  **Fix:** Apply the `requireAuth` middleware or move the route under the authenticated router.

... (one section per rule)

## Endpoint map
<table of method, path, file:line, authenticated yes/no/unclear>

## Items needing your input
<UNCLEAR items: what evidence would resolve each>
```

Keep each fix to one or two sentences. Show the fix in the project's own language when it is short.

### Step 6: Summarize in chat

Reply with the summary table, the list of FAIL items with file references, and the path to the report. Keep it short.

## Boundaries

- **Read-only by default.** Do not modify code or config during an audit. Offer fixes; apply them only if the user asks.
- **No live testing unless asked.** Do not send requests to running endpoints, scan networks, or attempt logins. If the user wants dynamic checks, ask for the target, confirm they own it, and only then test the specific rule requested.
- **Do not print secrets.** If you find a real key or password in the code, report its location and type, and redact the value in the report.
- **Be honest about limits.** A static review cannot prove runtime behavior. Say so in the report's scope section.
- **Scale to the project.** A small project may need a few minutes of reading. A large monorepo may need the user to point to the API service first. Ask if the scope is unclear.
