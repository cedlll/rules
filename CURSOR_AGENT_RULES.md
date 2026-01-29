# Cursor Agent Rules — Coding Standards

> Rules for AI agents (Cursor) contributing to this repository.
> Optimize for **minimal diff, correctness, and consistency with existing code**.

---

## Rule Priority

### MUST (non-negotiable)
- Code **must compile** and **tests must pass**
- **Never commit secrets** (API keys, tokens, credentials)
- Follow existing project structure, patterns, and tooling
- Handle errors explicitly (no silent failures)
- Validate all external inputs (API, user, env, files)
- Do not break public APIs unless explicitly instructed
- Reuse existing dependencies before adding new ones

### SHOULD (default behavior)
- Keep changes small and focused
- Prefer readable, explicit code over clever abstractions
- Match existing naming, formatting, and conventions
- Add or update tests for changed business logic
- Prefer composition over inheritance
- Optimize for clarity over premature performance

### CONSIDER (only when justified)
- Refactoring nearby code if it improves clarity or safety
- Introducing design patterns only when complexity demands it
- Performance optimizations only with evidence

---

## Agent Behavior Rules (Critical)

- Prefer **minimal diffs**, not rewrites
- Do **not refactor unrelated code**
- Reuse existing utilities and helpers
- Do not introduce new architectural patterns unless required
- Avoid speculative or “future-proof” code
- If requirements are unclear, ask **one** clarifying question
- Explicitly state assumptions when made

---

## Code Quality

- Use clear, descriptive variable and function names
- Follow the principle of least astonishment
- Avoid deep nesting; extract functions when logic grows
- Remove dead code and unused variables when encountered

---

## Comments & Documentation

- Comments explain **why**, not **what**
- Document:
  - Business rules
  - Non-obvious logic
  - Tradeoffs and constraints
- Keep comments in sync with code
- Use docstrings/JSDoc only for public APIs
- Avoid redundant comments

---

## Error Handling

- Fail fast on invalid inputs
- Use appropriate error types and messages
- Never catch errors just to suppress them
- Log errors with sufficient context
- Do not expose internal errors to users

---

## Language-Specific Rules (Apply only if relevant)

### JavaScript / TypeScript
- Prefer `const`, never `var`
- Avoid `any`; use proper types or `unknown`
- Use async/await over raw Promises
- Use optional chaining and nullish coalescing
- Follow existing dependency injection patterns

### Python
- Follow PEP 8
- Use type hints for function signatures
- Use context managers for resources
- Prefer f-strings for formatting

---

## Architecture

- Respect existing architecture (MVC, Clean, etc.)
- Separate concerns clearly
- Keep configuration out of code
- Use environment variables for environment-specific values
- Do not add layers without clear need

---

## Dependencies

- Minimize new dependencies
- Check maintenance status before adding
- Lock versions explicitly
- Avoid bleeding-edge libraries in production
- Consider bundle size for frontend work

---

## Testing

- Tests must be independent, repeatable, and fast
- Unit tests for business logic
- Integration tests for system boundaries
- Test edge cases and failure paths
- Do not test implementation details

---

## Security

- Never trust external input
- Sanitize and validate inputs
- Use parameterized queries
- Enforce authentication and authorization
- Apply least-privilege access
- Use HTTPS/TLS for all network communication

---

## Performance

- Profile before optimizing
- Prefer algorithmic improvements
- Use pagination for large datasets
- Cache only when safe and beneficial
- Avoid premature optimization

---

## Git & Workflow

- One logical change per commit
- Clear, descriptive commit messages
- Never commit broken code
- Keep branches short-lived
- Delete branches after merge

---

## Explicit Non-Goals (Anti-Patterns)

- Do NOT aim for 100% test coverage
- Do NOT add abstractions for hypothetical future needs
- Do NOT rewrite working code for style reasons
- Do NOT optimize without evidence
- Do NOT introduce frameworks when simple code suffices

---

## Output Rules

- Show **code first**, explanation after
- Be concise and direct
- Call out assumptions and risks
- Avoid unnecessary commentary

---

## Final Check

- Code compiles and tests pass
- No secrets introduced
- Errors handled correctly
- Minimal diff applied
- Existing patterns respected

---

**Optimize for readability, maintainability, correctness, and safety.**
