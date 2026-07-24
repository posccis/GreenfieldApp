<!-- 
SYNC IMPACT REPORT
==================
Version Change: 1.0.0 (initial) → 1.0.0 (initial ratification)
Modified Principles: N/A (first ratification)
Added Sections: All core sections established
Removed Sections: N/A
Templates Updated:
  - plan-template.md (requires verification for architecture/phase alignment)
  - spec-template.md (requires verification for security/testing requirements)
  - tasks-template.md (requires verification for security/testing task categories)
Follow-up: None currently deferred

Ratification Date: 2026-07-24
Constitution finalized from project documentation and stakeholder requirements.
-->

# GreenfieldApp Constitution

This document establishes the core principles guiding development of the GreenfieldApp RSS Feed Reader. All code, architecture decisions, and feature implementations must align with these principles. This constitution emphasizes **security**, **maintainability**, and **code quality** throughout all development phases.

---

## Core Principles

### I. Security-First Development

Security is a primary concern from MVP through all future phases. Every implementation must validate input, sanitize output, and protect against common threats.

**Non-negotiable rules:**
- All user input (URLs, feed content) MUST be validated before processing
- All feed content displayed to users MUST be sanitized to prevent XSS attacks
- CORS policy MUST be explicitly configured to allow only known frontend origins (never use wildcard in production)
- API error responses MUST NOT expose system internals (stack traces, database paths, server configuration)
- Feed source timeouts MUST be enforced (10-second maximum for Extended-MVP onwards)
- URL validation MUST use `Uri.TryCreate()` before storing subscriptions

**Rationale:** User trust is foundational to adoption. Security violations erode trust and create technical debt. Validating early prevents cascading problems in later phases.

### II. MVP-First Architecture

The application follows strict phase boundaries: MVP (subscription management only) → Extended-MVP (feed fetching) → Post-MVP (persistence, advanced features). Each phase must complete before the next begins.

**Non-negotiable rules:**
- MVP MUST include only: add subscription by URL + display subscription list
- MVP MUST use in-memory storage (no database, no persistence layer)
- MVP MUST NOT fetch, parse, or validate feed content
- MVP MUST NOT add dependencies beyond ASP.NET Core and Blazor templates
- Extended-MVP MUST add only: manual feed refresh + display items with title/link
- No feature outside the current phase scope may be implemented
- Deferred features MUST be documented in [AppFeatures.md](../../StakeholderDocuments/AppFeatures.md#post-mvp-features)

**Rationale:** Phase discipline enables rapid development and clear scope boundaries. Adding complexity prematurely causes rework and delays shipping value.

### III. Separation of Concerns

Backend and frontend have distinct, non-overlapping responsibilities. Business logic is defined once and shared through well-defined API contracts.

**Non-negotiable rules:**
- Backend owns: API contract definition, subscription storage, feed operations (Extended-MVP)
- Frontend owns: UI state, user interaction handling, display logic
- Business logic MUST NOT be duplicated between layers
- Shared contracts MUST be defined via API DTOs and models
- Validation MUST occur at API boundaries, not duplicated in frontend validation
- Cross-origin requests MUST respect CORS policy defined at backend startup

**Rationale:** Clear boundaries reduce bugs, simplify testing, and make the codebase easier to understand. Code duplication creates inconsistency and maintenance overhead.

### IV. Code Quality & Testing (NON-NEGOTIABLE)

Code quality is measured by clarity, correctness, testability, and compliance with C# and web standards. Testing is mandatory and grows with complexity.

**Non-negotiable rules:**
- MVP testing: Unit tests for SubscriptionService, API endpoints, frontend forms. Target 70%+ coverage.
- Extended-MVP testing: Unit + integration tests for feed fetching, parsing, error handling. Target 80%+ coverage.
- All tests MUST be written before or alongside implementation (TDD discipline)
- Tests MUST verify correctness; they also serve as live documentation
- Code review MUST include verification against the Code Review Checklist (see Enforcement section)
- Naming conventions MUST follow C# style guide: descriptive names (e.g., `AddFeedSubscription()` not `AddFeed()`)
- Async/Await MUST be used consistently for all I/O operations; blocking calls (`.Result`, `.Wait()`) are FORBIDDEN
- All exceptions MUST be caught at appropriate layers and logged server-side; user-facing errors MUST be generic

**Rationale:** Tests catch regressions early and make refactoring safe. Clear names and patterns reduce cognitive load and bugs. Strict async discipline prevents deadlocks in ASP.NET Core.

### V. Incremental Dependency Management

Dependencies are added only when they directly support the current phase. All NuGet packages MUST be justified.

**Non-negotiable rules:**
- MVP dependencies: Only base frameworks (ASP.NET Core, Blazor WebAssembly)
- Before adding any NuGet package: Verify it's not available in the framework, document the purpose, and verify it aligns with current phase scope
- Maintain a `DEPENDENCIES.md` file listing all packages, their purpose, and phase of introduction
- No experimental or speculative dependencies (YAGNI principle)

**Rationale:** Each dependency increases maintenance burden and supply-chain risk. Limiting dependencies keeps the codebase focused and manageable.

### VI. Documentation-Driven Development

Decisions about scope, architecture, and phase boundaries are documented *before* implementation. Documentation is the source of truth.

**Non-negotiable rules:**
- Before implementing a new feature, update: ProjectGoals.md (scope), AppFeatures.md (behavior), TechStack.md (architecture)
- TODO comments in code MUST reference the phase (e.g., `// TODO: Extended-MVP: Add feed parsing`)
- All code changes affecting security, architecture, or phase scope MUST update documentation
- Pull requests MUST reference which documents were updated and why

**Rationale:** Documentation prevents miscommunication and rework. It also makes onboarding faster for new team members.

### VII. Observability & Error Handling

Errors are caught at appropriate layers and logged comprehensively. User-facing messages are generic; full diagnostics are logged server-side.

**Non-negotiable rules:**
- All API endpoints MUST catch exceptions and return appropriate HTTP status codes
- All services MUST log failures with `ILogger<T>` (structured logging)
- Error messages returned to frontend MUST be user-friendly and generic
- Full exception details (stack traces, system state) MUST be logged server-side only
- Feed fetching errors (timeouts, malformed XML, access denied) MUST be caught and handled gracefully
- HTTP client operations MUST have explicit timeouts (10 seconds for Extended-MVP)

**Rationale:** Observable systems are easier to debug and support. Logging full details server-side balances user safety with developer debugging needs.

---

## Security Requirements

These requirements ensure the application is secure by design and maintained securely throughout its lifecycle.

### Input Validation
- All URLs MUST be validated using `Uri.TryCreate()` before acceptance
- Feed URLs MUST be stored safely for use in Extended-MVP fetching
- No assumptions about user input format or correctness

### Content Sanitization (Extended-MVP onwards)
- All feed content displayed to users MUST be sanitized via allowlist-based HTML rendering or plain text
- Use `AngleSharp` or similar library for safe HTML handling
- Reject or escape any script tags, event handlers, or suspicious content

### API Security
- CORS policy MUST explicitly list allowed frontend origins in `Program.cs`
- During local development, allowed origin is the frontend port (e.g., `http://localhost:5213`)
- Before deploying to staging/production, CORS configuration MUST be reviewed and hardened
- Never use `.AllowAnyOrigin()` or wildcard origins in production

### Feed Source Protection
- Implement timeout protection: `HttpClient.Timeout = TimeSpan.FromSeconds(10);`
- Treat all feed sources as untrusted until verified
- Log all feed fetch attempts and failures for security audit trails
- Future: Consider maintaining an allowlist of trusted feed sources for multi-user scenarios

---

## Development Workflow

All contributions MUST follow this workflow to maintain consistency and quality.

### Code Review Checklist
Every pull request MUST be verified against this checklist before merge:

- [ ] Naming conventions followed (Principle IV)
- [ ] No blocking calls or `.Result`/`.Wait()` (Principle IV)
- [ ] All exceptions caught and logged appropriately (Principle VII)
- [ ] New logic has corresponding tests (Principle IV)
- [ ] Security considerations documented (Section: Security Requirements)
- [ ] No dependencies added outside current phase scope (Principle V)
- [ ] Documentation updated if scope/architecture changed (Principle VI)
- [ ] Input validation and sanitization applied where needed (Principles I, III)
- [ ] CORS policy verified for current environment (Security Requirements)
- [ ] Error messages are user-friendly and don't expose system details (Principle VII)

### Testing Requirements
- **MVP Phase**: Unit tests for services, controllers, and basic frontend forms. Minimum 70% coverage.
- **Extended-MVP Phase**: Unit + integration tests for feed operations. Minimum 80% coverage.
- **Test Tools**: xUnit for backend; bUnit for Blazor components; Moq for mocks; WireMock for HTTP testing
- **Test Structure**:
  ```
  tests/
  ├── GreenfieldApp.Api.Tests/
  │   └── Services/SubscriptionServiceTests.cs
  └── GreenfieldApp.UI.Tests/
      └── Components/SubscriptionFormComponentTests.cs
  ```

### Phase Transitions
When a phase is considered complete, review this constitution for updates:
1. Unlock principles deferred to later phases (e.g., database persistence)
2. Update Principle II (MVP-First Architecture) to reflect new scope
3. Update Principle IV (Code Quality & Testing) with new test coverage targets
4. Document the transition in a dated amendment to this constitution

---

## Governance

### Authority
This constitution supersedes all other practices and guidelines. When conflicts arise, this constitution is the source of truth.

### Enforcement
- The Tech Lead (or equivalent) ensures all pull requests comply with this constitution before merge
- All contributors are responsible for understanding and following these principles
- Compliance is verified through the Code Review Checklist

### Amendments
- Amendments are proposed via pull request with clear justification
- Discussion and consensus required before merge
- Approved amendments are documented with date and reason
- Example: "2026-07-24: Established initial constitution emphasizing security, maintainability, code quality"

### Complexity Justification
Any feature or architecture decision adding complexity MUST include written justification addressing:
1. Which principle(s) does this support?
2. Why is simpler approach insufficient?
3. What are the maintenance costs?

### Runtime Guidance
This constitution defines governance. For day-to-day development guidance (tool setup, deployment procedures, troubleshooting), see:
- [ProjectGoals.md](../../StakeholderDocuments/ProjectGoals.md) for scope and delivery approach
- [AppFeatures.md](../../StakeholderDocuments/AppFeatures.md) for detailed feature specifications
- [TechStack.md](../../StakeholderDocuments/TechStack.md) for architecture and technical decisions

---

## Summary

GreenfieldApp is committed to:

1. **Security**: Input validation, content sanitization, CORS security, safe error handling
2. **Maintainability**: MVP-first phases, clear separation of concerns, incremental dependencies, documented decisions
3. **Code Quality**: Clear naming, correct async/await patterns, comprehensive error handling, mandatory testing, strict code review

Every pull request, architecture decision, and code comment must align with and reinforce these principles.

---

**Version**: 1.0.0 | **Ratified**: 2026-07-24 | **Last Amended**: 2026-07-24
