VAELTRIXLABS

Engineering Master Specification

Document: VAELTRIXLABS-ENGINEERING-MASTER.md
Version: 1.0.0
Status: Initial Specification
Project: VaeltrixLabs Official Website
Document Type: Product & Engineering Specification
Primary Purpose: Single Source of Truth (SSOT)

01. PROJECT OVERVIEW

1.1 Project Identity

Project Name: VaeltrixLabs Official Website

Organization: VaeltrixLabs

Primary Product: VaeltrixAI

Project Category: Corporate Technology Website / AI Technology Ecosystem

Target Platform:

- Desktop browsers
- Mobile browsers
- Tablets

Deployment Platform: Vercel

Source Control: GitHub

1.2 Project Vision

Build a professional corporate website that establishes VaeltrixLabs as an independent technology brand focused on artificial intelligence, research, engineering, and technology development.

The website must represent a growing technology ecosystem rather than a personal developer portfolio or a single-product landing page.

1.3 Brand Positioning

VaeltrixLabs is the parent brand.

VaeltrixAI is one of its products.

Future products, platforms, developer tools, and technologies may become part of the VaeltrixLabs ecosystem.

Core disciplines:

- Artificial Intelligence
- Research
- Engineering
- Software Development
- Developer Technology
- Intelligent Systems

1.4 Design References

The website should take conceptual inspiration from:

- Anthropic: editorial presentation, typography, content hierarchy, whitespace.
- OpenAI: technology positioning, product ecosystem, research presentation, modern interface.

These references are directional only.

Do not reproduce proprietary layouts, copywriting, logos, illustrations, or distinctive visual assets.

VaeltrixLabs must maintain its own visual identity.

1.5 Project Principles

1. Professionalism over decoration.
2. Real functionality over simulated functionality.
3. Performance over unnecessary animation.
4. Accessibility by default.
5. Security by design.
6. Maintainability over premature complexity.
7. Accurate company communication.
8. Mobile-first usability.

02. PRODUCT REQUIREMENTS DOCUMENT (PRD)

2.1 Product Objective

The website must:

- Establish VaeltrixLabs' corporate identity.
- Present its products and technology ecosystem.
- Communicate research and engineering activities.
- Provide developer-facing information.
- Publish company news and announcements.
- Provide official contact information.
- Establish a trustworthy public presence.

2.2 Target Audiences

Primary audiences:

1. General technology users.
2. AI developers.
3. Software engineers.
4. Researchers and technology enthusiasts.
5. Potential partners.
6. Existing VaeltrixAI users.

2.3 Functional Requirements

FR-001: Homepage

The homepage must contain:

- Main navigation.
- Hero section.
- Company positioning.
- Company approach.
- Product showcase.
- Research section.
- Technology section.
- Developer ecosystem section.
- Latest news.
- Contact call-to-action.
- Footer.

FR-002: Product Directory

Route: "/products"

Requirements:

- Display published products.
- Product name and description.
- Product category.
- Product status where verified.
- Product destination.
- Responsive product grid.

FR-003: Product Details

Route: "/products/[slug]"

Requirements:

- Dynamic product rendering.
- Product overview.
- Product capabilities.
- Product links.
- Metadata and social previews.
- Not-found handling.

Initial product:

- VaeltrixAI.

Do not invent future products.

FR-004: Research

Routes:

- "/research"
- "/research/publications"
- "/research/[slug]"

Requirements:

- Research index.
- Article detail pages.
- Publication listings.
- Author and publication metadata when available.
- MDX content support.

Do not fabricate research results or scientific claims.

FR-005: Technology

Routes:

- "/technology"
- "/technology/engineering"
- "/technology/infrastructure"

Requirements:

- Present engineering disciplines.
- Explain technology architecture at an appropriate public level.
- Support technical articles.
- Avoid disclosing internal secrets.

FR-006: Developer Ecosystem

Routes:

- "/developers"
- "/developers/api"
- "/developers/sdk"
- "/developers/documentation"
- "/developers/resources"

Requirements:

- Explain available developer services.
- Link to actual documentation.
- Present API and SDK availability accurately.
- Clearly distinguish available and planned capabilities.

FR-007: Company

Routes:

- "/company"
- "/company/about"
- "/company/mission"
- "/company/news"
- "/company/news/[slug]"
- "/company/contact"
- "/company/careers"

Requirements:

- Company information.
- Mission and values.
- News and announcements.
- Contact information.
- Careers page only when legitimate opportunities exist.

FR-008: Legal

Routes:

- "/privacy"
- "/terms"
- "/security"
- "/cookies"

Requirements:

- Accurate legal information.
- Consistent navigation.
- Last-updated metadata.
- No fabricated certifications or compliance claims.

FR-009: Search

Route: "/search"

Requirements:

- Search published products.
- Search research articles.
- Search news.
- Display relevant results.
- Empty-state handling.
- Keyboard accessibility.

FR-010: Contact

Route: "/company/contact"

Requirements:

- Contact form.
- Input validation.
- Server-side processing.
- Spam protection.
- Rate limiting.
- Clear success and failure states.

Email delivery is optional until a provider is configured.

Never report successful delivery when no delivery provider has confirmed it.

FR-011: Theme

Requirements:

- Light theme.
- Dark theme.
- Persistent preference where supported.
- Respect system preference by default.
- No hydration mismatch.
- Accessible theme controls.

FR-012: Responsive Navigation

Requirements:

- Desktop navigation.
- Mobile navigation.
- Keyboard interaction.
- Accessible menu controls.
- No horizontal overflow.

03. SOFTWARE ARCHITECTURE DOCUMENT (SAD)

3.1 Architecture Style

Use a static-first Next.js architecture with server-side capabilities where necessary.

Prefer React Server Components by default.

Use Client Components only for genuinely interactive functionality.

3.2 Technology Stack

Core:

- Next.js App Router
- React
- TypeScript
- Tailwind CSS

UI:

- Lucide React
- Motion
- Custom reusable components

Content:

- MDX
- Local content repository

Validation:

- Zod

Testing:

- Vitest
- React Testing Library
- Playwright

Infrastructure:

- GitHub
- Vercel
- pnpm

3.3 Rendering Strategy

Homepage:

- Static Generation.

Product pages:

- Static Generation.

Research pages:

- Static Generation.

News:

- Static Generation with revalidation when required.

Legal pages:

- Static Generation.

Contact:

- Server-side processing.

Search:

- Local indexed content or a server endpoint.

Do not use client-side rendering for static content without a technical reason.

3.4 Routing Strategy

Use Next.js App Router.

Route groups may be used to organize layouts without changing public URLs.

Use dynamic routes for content-driven pages.

Implement proper not-found handling.

3.5 Content Architecture

Use MDX for:

- Products.
- Research articles.
- Publications.
- News.

Content must have validated metadata.

Recommended metadata:

- title
- slug
- description
- publishedAt
- updatedAt
- category
- status
- image
- authors (where applicable)

Do not publish draft content.

3.6 Data Architecture

Initial version:

- No mandatory external database.
- Use repository-based content.
- Keep configuration centralized.

Only introduce a database when a concrete requirement justifies it.

3.7 API Architecture

Only create API endpoints that provide actual functionality.

Initial endpoints:

- "POST /api/contact"
- "GET /api/search"

Every endpoint must include:

- Input validation.
- Appropriate error responses.
- Server-side execution.
- Rate limiting where applicable.
- No secret exposure.

3.8 Architecture Constraints

- Do not introduce unnecessary microservices.
- Do not introduce an artificial backend dependency.
- Do not duplicate product content across components.
- Do not create fake APIs.
- Do not add dependencies without justification.
- Do not use "any" as a shortcut.
- Do not expose server credentials to browser code.

04. DESIGN SYSTEM SPECIFICATION

4.1 Design Direction

Editorial Minimalism × Modern AI Technology.

Visual references:

- Anthropic editorial approach.
- OpenAI technology-oriented presentation.

The final design must be original to VaeltrixLabs.

4.2 Color Tokens

Initial light palette:

- Background: #F8F8F5
- Surface: #FFFFFF
- Foreground: #171819
- Secondary: #737579
- Border: #E6E6E1
- Accent: #6558D3

Initial dark palette:

- Background: #101113
- Surface: #191B1F
- Foreground: #F4F4F2
- Secondary: #A2A4AA
- Border: #303238
- Accent: #9A8EFF

These are proposed tokens and may be refined after visual QA.

4.3 Typography

Preferred font family:

- Geist Sans.
- Geist Mono.

Hierarchy:

- Hero: 64–80px desktop.
- Section heading: 40–52px desktop.
- Card heading: 20–24px.
- Body: 16–18px.
- Caption: 12–14px.

Use fluid typography for smaller screens.

4.4 Layout

- Maximum content width: approximately 1440px.
- Consistent spacing scale.
- Responsive grid system.
- Editorial whitespace.
- Consistent alignment.
- Avoid unnecessary visual density.

4.5 Components

Reusable components should include:

- Navbar.
- Footer.
- Mobile menu.
- Buttons.
- Containers.
- Section headings.
- Product cards.
- Research cards.
- News cards.
- Breadcrumbs.
- Dialogs.
- Inputs.
- Textareas.
- Theme toggle.
- Loading states.

4.6 Animation

Use animation sparingly.

Requirements:

- Respect reduced-motion preferences.
- Avoid blocking navigation.
- Avoid expensive continuous animations.
- Avoid layout shifts.
- Keep interactions responsive.

4.7 Accessibility

Target WCAG 2.2 AA where applicable.

Requirements:

- Semantic HTML.
- Keyboard navigation.
- Visible focus states.
- Accessible form labels.
- Appropriate color contrast.
- Descriptive alternative text.
- Reduced-motion support.

05. CONTENT ARCHITECTURE

5.1 Content Governance

All public content must be accurate and approved.

Never invent:

- Company statistics.
- Number of employees.
- Customer counts.
- Research achievements.
- Partnerships.
- Certifications.
- Product capabilities.
- Awards.
- Customer testimonials.

When information is unavailable, omit it or explicitly mark it as pending internal approval.

5.2 Product Status

Use clearly defined statuses:

- Available.
- Beta.
- Preview.
- Planned.
- Deprecated.

Only use a status when it is supported by the actual product state.

5.3 Content Ownership

Company content belongs to VaeltrixLabs.

Product information must remain consistent with the official product documentation.

Avoid duplicated sources of truth.

06. SECURITY REQUIREMENTS

6.1 Security Principles

- Secure by default.
- Least privilege.
- Defense in depth.
- Server-side secret management.
- Explicit input validation.

6.2 Application Security

Implement:

- Appropriate Content Security Policy.
- Strict Transport Security.
- X-Content-Type-Options.
- Referrer-Policy.
- Frame protection through CSP.
- Safe output rendering.
- Secure form processing.
- Request validation.

6.3 Input Validation

Use Zod for external input validation.

Never trust client-side validation alone.

Validate:

- Required fields.
- Maximum lengths.
- Email formats.
- Request content.
- Allowed input types.

6.4 Rate Limiting

Protect public endpoints.

Rate limiting must be enforced through a mechanism that works across production instances.

Do not rely solely on in-memory counters in serverless environments.

6.5 Secret Management

- Never commit secrets.
- Never expose private API keys.
- Use environment variables.
- Validate required configuration.
- Avoid logging credentials.

6.6 Contact Form Security

Implement:

- Server-side validation.
- Spam protection.
- Rate limiting.
- Input size restrictions.
- Safe error messages.
- Email provider error handling.

6.7 Privacy

Collect only necessary personal information.

Document actual analytics, cookies, contact processing, and third-party services.

Do not claim privacy or regulatory compliance without verification.

6.8 Security Verification

Before production:

- Review dependencies.
- Audit exposed routes.
- Check security headers.
- Test validation.
- Test rate limiting.
- Check for secret leakage.
- Review error responses.

07. CODING CONVENTIONS

7.1 TypeScript

- Enable strict mode.
- Avoid implicit any.
- Define explicit types for shared data.
- Avoid unsafe type assertions.
- Validate untrusted data at boundaries.

7.2 Naming

Components:

- PascalCase.

Functions:

- camelCase.

Constants:

- UPPER_SNAKE_CASE when appropriate.

Files:

- kebab-case.

Types and interfaces:

- PascalCase.

7.3 React

- Prefer functional components.
- Prefer Server Components.
- Minimize useEffect.
- Keep components focused.
- Extract reusable logic.
- Avoid unnecessary state.
- Avoid unnecessary client boundaries.

7.4 Component Design

Components must have:

- Clear responsibilities.
- Explicit props.
- Predictable rendering.
- Accessible markup.
- Consistent styling.

Avoid:

- Giant components.
- Duplicated layouts.
- Overly generic abstractions.
- Unnecessary prop drilling.

7.5 Error Handling

- Handle expected errors explicitly.
- Do not silently swallow errors.
- Avoid exposing internal stack traces.
- Provide user-readable feedback.
- Log useful diagnostic information without sensitive data.

7.6 Git Conventions

Suggested commit prefixes:

- "feat:"
- "fix:"
- "refactor:"
- "style:"
- "docs:"
- "test:"
- "chore:"
- "security:"

Use small, reviewable commits.

08. IMPLEMENTATION ROADMAP

Phase 01 — Foundation

Tasks:

- Initialize Next.js.
- Configure TypeScript.
- Configure Tailwind.
- Configure package manager.
- Create project structure.
- Configure linting and formatting.
- Configure test infrastructure.

Deliverables:

- Working development environment.
- Successful initial production build.
- Initial architecture documentation.

Phase 02 — Brand & Design System

Tasks:

- Integrate official brand assets.
- Implement typography.
- Define design tokens.
- Implement responsive containers.
- Build navigation and footer.
- Implement theme switching.
- Establish reusable components.

Deliverables:

- Consistent visual foundation.
- Responsive component system.
- Light and dark themes.

Phase 03 — Homepage

Tasks:

- Build hero.
- Build company approach.
- Build products section.
- Build research section.
- Build technology section.
- Build developer section.
- Build news section.
- Build CTA and footer.

Deliverables:

- Complete homepage.
- Responsive layouts.
- Verified navigation.

Phase 04 — Products & Research

Tasks:

- Implement content system.
- Implement product directory.
- Implement product details.
- Implement research listing.
- Implement publication pages.
- Implement dynamic metadata.

Deliverables:

- Functional content-driven pages.
- Validated content metadata.
- Correct not-found behavior.

Phase 05 — Company & Developers

Tasks:

- Company pages.
- Mission page.
- News system.
- Contact page.
- Developer pages.
- API and SDK information.

Deliverables:

- Complete corporate information architecture.
- Accurate developer information.
- Functional contact interface.

Phase 06 — Infrastructure

Tasks:

- Search.
- Contact endpoint.
- Validation.
- Rate limiting.
- SEO.
- Sitemap.
- Robots.
- Structured data.
- Security headers.

Deliverables:

- Production-capable application infrastructure.

Phase 07 — Quality Assurance

Tasks:

- Unit tests.
- Integration tests.
- E2E tests.
- Accessibility testing.
- Mobile testing.
- Performance testing.
- Security review.

Deliverables:

- QA report.
- Fixed critical and high-priority defects.

Phase 08 — Production Launch

Tasks:

- GitHub integration.
- Vercel configuration.
- Environment setup.
- Domain setup.
- Production deployment.
- Smoke tests.
- Documentation.

Deliverables:

- Verified production website.
- Deployment documentation.
- Release record.

09. COMPLETE IMPLEMENTATION CHECKLIST

Foundation

- [ ] Next.js initialized.
- [ ] TypeScript strict mode enabled.
- [ ] Tailwind configured.
- [ ] Package manager configured.
- [ ] ESLint configured.
- [ ] Prettier configured.
- [ ] Git ignore configured.
- [ ] Environment example documented.
- [ ] Build succeeds.

Design

- [ ] Brand assets integrated.
- [ ] Typography implemented.
- [ ] Color tokens implemented.
- [ ] Light mode implemented.
- [ ] Dark mode implemented.
- [ ] Navbar implemented.
- [ ] Footer implemented.
- [ ] Mobile menu implemented.
- [ ] Responsive grid implemented.
- [ ] Accessibility states implemented.

Pages

- [ ] Homepage.
- [ ] Products.
- [ ] Product details.
- [ ] Research.
- [ ] Publications.
- [ ] Research details.
- [ ] Technology.
- [ ] Engineering.
- [ ] Infrastructure.
- [ ] Developers.
- [ ] API.
- [ ] SDK.
- [ ] Documentation.
- [ ] Resources.
- [ ] Company.
- [ ] About.
- [ ] Mission.
- [ ] News.
- [ ] News details.
- [ ] Contact.
- [ ] Careers.
- [ ] Search.
- [ ] Privacy.
- [ ] Terms.
- [ ] Security.
- [ ] Cookies.
- [ ] Not found.

Infrastructure

- [ ] MDX content loader.
- [ ] Content validation.
- [ ] Search implementation.
- [ ] Contact processing.
- [ ] Rate limiting.
- [ ] SEO metadata.
- [ ] Sitemap.
- [ ] Robots.
- [ ] Structured data.
- [ ] Security headers.
- [ ] Error handling.

Quality

- [ ] Unit tests.
- [ ] Integration tests.
- [ ] E2E tests.
- [ ] Mobile verification.
- [ ] Accessibility review.
- [ ] Performance review.
- [ ] Dependency audit.
- [ ] Secret scanning.

Deployment

- [ ] GitHub repository.
- [ ] Production branch.
- [ ] CI workflow.
- [ ] Vercel integration.
- [ ] Environment configuration.
- [ ] Domain configuration.
- [ ] HTTPS verified.
- [ ] Production smoke tests.
- [ ] Release documentation.

10. ACCEPTANCE CRITERIA

Phase 01

PASS when:

- Development server starts.
- TypeScript checks pass.
- Lint checks pass.
- Production build succeeds.
- Project structure follows the approved architecture.

Phase 02

PASS when:

- Design tokens are centralized.
- Brand assets are correct.
- Theme switching works.
- Shared components are responsive.
- Keyboard accessibility is verified.

Phase 03

PASS when:

- All homepage sections render.
- Navigation works.
- No placeholder content is presented as factual.
- Mobile layout has no horizontal overflow.
- Images do not cause significant layout shifts.

Phase 04

PASS when:

- Dynamic routes work.
- MDX content loads correctly.
- Invalid slugs return not found.
- Metadata is correct.
- Draft content is not published.

Phase 05

PASS when:

- All required company pages work.
- Developer information is accurate.
- Contact form validation works.
- Missing email configuration is handled honestly.

Phase 06

PASS when:

- Search returns relevant published content.
- Contact endpoint validates input.
- Rate limiting works across instances.
- Security headers are verified.
- SEO endpoints are accessible.

Phase 07

PASS when:

- All required tests pass.
- Critical and high-severity defects are resolved.
- Accessibility review is completed.
- Performance targets are tested.
- Security review is documented.

Phase 08

PASS when:

- Production deployment succeeds.
- Custom domain works.
- HTTPS works.
- Production environment variables are correct.
- Smoke tests pass.
- Rollback procedure is documented.

Release Gate

No phase may be declared complete solely because code has been generated.

Every acceptance criterion must be verified.

11. TESTING & QUALITY ASSURANCE

Required testing layers:

Unit Tests

Test:

- Utility functions.
- Content parsing.
- Validation.
- Search logic.

Integration Tests

Test:

- API endpoints.
- Contact processing.
- Content loading.
- Error handling.

E2E Tests

Test:

- Navigation.
- Product pages.
- Search.
- Theme switching.
- Contact form.
- Responsive behavior.

Performance

Targets:

- LCP <= 2.5 seconds.
- INP <= 200 milliseconds.
- CLS <= 0.1.
- Lighthouse Performance >= 90 under representative test conditions.

These are targets, not guaranteed results.

Accessibility

Target WCAG 2.2 AA.

12. DEPLOYMENT & OPERATIONS

12.1 Hosting

Primary hosting: Vercel.

Source control: GitHub.

Production branch: "main".

Preview deployment: Pull requests.

12.2 Environment

Provide ".env.example".

Never commit actual production secrets.

Validate configuration on server startup or at the appropriate execution boundary.

12.3 CI

CI should run:

1. Dependency installation.
2. Type checking.
3. Linting.
4. Unit tests.
5. Production build.
6. Additional integration and E2E tests where configured.

12.4 Rollback

Document:

- Previous production deployment.
- Deployment rollback procedure.
- Environment configuration recovery.
- Post-rollback verification.

13. AI CODING AGENT INSTRUCTIONS

This section is mandatory for Claude and other AI coding agents.

13.1 Authority

This document is the primary engineering specification.

Follow its requirements unless the project owner explicitly approves a change.

Do not silently reinterpret requirements.

13.2 Repository Inspection

Before implementation:

1. Inspect the complete existing repository.
2. Identify existing files and dependencies.
3. Identify framework and runtime versions.
4. Identify existing implementation.
5. Compare the repository with the approved architecture.
6. Report conflicts before destructive changes.

Never assume the repository is empty.

Never invent existing project files.

13.3 Implementation Rules

- Implement actual functionality.
- Avoid fake functionality.
- Avoid unnecessary dependencies.
- Avoid unrelated refactoring.
- Preserve working code.
- Maintain TypeScript strictness.
- Keep components reusable.
- Follow established conventions.
- Do not fabricate public company information.
- Do not introduce unapproved external services.

13.4 Phase Discipline

Work one phase at a time.

Before each phase:

- Identify requirements.
- Identify dependencies.
- Identify affected files.
- Define implementation plan.

After each phase:

- Run applicable checks.
- Review changes.
- Verify acceptance criteria.
- Report failures.
- Update the implementation checklist.

Do not mark incomplete requirements as complete.

13.5 Change Control

If a requirement conflicts with the actual repository:

1. Explain the conflict.
2. Identify affected requirements.
3. Propose a minimal solution.
4. Wait for approval when the change materially alters architecture, scope, security, or product behavior.

Do not silently remove requirements.

13.6 Reporting Format

After every phase, report:

- Phase name.
- Implementation summary.
- Files created.
- Files modified.
- Dependencies added or removed.
- Tests executed.
- Build status.
- Acceptance criteria status.
- Known limitations.
- Remaining tasks.

13.7 Completion Rule

Code generation does not equal completion.

A phase is complete only when its implementation has been verified against its acceptance criteria.

14. CHANGE MANAGEMENT

14.1 Document Versioning

Use semantic document versioning:

- MAJOR: Significant architecture or scope changes.
- MINOR: New requirements or features.
- PATCH: Clarifications and non-breaking corrections.

14.2 Change Approval

The project owner approves material changes to:

- Product scope.
- Brand identity.
- Architecture.
- Technology stack.
- Security policy.
- Public product claims.

14.3 Single Source of Truth

This document governs project requirements and implementation decisions.

Other documentation may provide implementation details but must not silently contradict this specification.

If a conflict is found, record it and resolve it explicitly.

FINAL PROJECT DIRECTIVE

Build VaeltrixLabs as a professional, scalable, maintainable corporate technology website.

The result must establish a distinct brand identity while providing a reliable platform for presenting products, research, engineering, developer resources, and company information.

The goal is not to imitate another technology company.

The goal is to establish VaeltrixLabs as a technology brand with its own identity, standards, and ecosystem.

Quality, accuracy, functionality, accessibility, security, and maintainability take precedence over development speed.

END OF SPECIFICATION