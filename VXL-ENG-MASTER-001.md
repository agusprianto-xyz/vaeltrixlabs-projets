VAELTRIXLABS ENGINEERING MASTER

Document ID: VXL-ENG-MASTER-001
Project: VaeltrixLabs Official Website
Version: 1.0.0
Status: FINAL — APPROVED SPECIFICATION
Document Type: Product Requirements + Software Architecture + Engineering Specification
Deployment Target: "vaeltrixlabs.vercel.app"
Official Domain: Undecided
Primary Framework: Next.js App Router
Repository: New, dedicated repository
Content Architecture: Local MDX
Supported Languages: Indonesian and English
Theme: Light and Dark

---

1. PROJECT OVERVIEW

1.1 Project Identity

VaeltrixLabs is the parent technology company and engineering organization behind the Vaeltrix ecosystem.

The website must represent VaeltrixLabs as a technology company working across:

- Artificial intelligence.
- AI platforms and products.
- Software engineering.
- Developer infrastructure.
- Research and experimentation.
- APIs, SDKs, and developer tools.
- Future technology products.

VaeltrixAI is one product within the broader Vaeltrix ecosystem. The website must not position VaeltrixLabs as merely the owner of a single AI chatbot.

1.2 Brand Positioning

Brand: VaeltrixLabs
Positioning: Technology company focused on AI platforms, software engineering, and emerging technologies.
Brand direction: Corporate, engineering-driven, research-oriented, and product-focused.

The website must communicate credibility, technical capability, clarity, and a long-term product vision.

Avoid:

- Generic AI startup language.
- Excessive marketing claims.
- Artificially inflated company scale.
- Unsupported performance or customer statistics.
- Founder-centric messaging.
- Generic AI-generated website aesthetics.

1.3 Project Objectives

1. Establish the official digital identity of VaeltrixLabs.
2. Present the company's products and technology ecosystem.
3. Publish research, engineering, and technical content.
4. Provide a structured developer entry point.
5. Establish a foundation for future products and company announcements.
6. Maintain a scalable architecture without unnecessary infrastructure.

1.4 Scope

Version 1.0.0 includes:

- Official corporate website.
- Homepage.
- Product directory and product detail pages.
- Research and publication pages.
- Technology and engineering pages.
- Developer resources.
- Company information.
- News and announcements.
- Contact information.
- Privacy, terms, security, and cookie pages.
- Bilingual content.
- Light and dark themes.
- Search across published website content.
- SEO and accessibility foundations.

Version 1.0.0 does not require:

- User authentication.
- User dashboards.
- Subscription or payment systems.
- Database-backed content management.
- Admin dashboard.
- Public user-generated content.
- AI chatbot integration.
- Custom backend service.
- Microservices.
- Kubernetes or Docker infrastructure.

These may be evaluated in future versions when justified by actual requirements.

---

2. PRODUCT REQUIREMENTS DOCUMENT (PRD)

2.1 Target Audiences

- Developers and software engineers.
- AI researchers and technology enthusiasts.
- Potential users of Vaeltrix products.
- Technical collaborators.
- Organizations and potential partners.
- General visitors seeking company information.

2.2 Functional Requirements

FR-001 — Homepage

The homepage must communicate:

- What VaeltrixLabs is.
- What the company builds.
- Its engineering and research direction.
- Its product ecosystem.
- How developers and visitors can explore its work.

FR-002 — Product Directory

Route: "/[locale]/products"

Requirements:

- Display published products.
- Provide product descriptions and categories.
- Link to individual product pages.
- Support draft and published content states.
- Support future product additions without modifying page architecture.

FR-003 — Product Detail

Route: "/[locale]/products/[slug]"

Each product may contain:

- Product name.
- Short description.
- Full description.
- Product status.
- Product category.
- Feature overview.
- Documentation link.
- Official product URL.
- Related resources.

Only verified product information may be published.

FR-004 — Research

Routes:

- "/[locale]/research"
- "/[locale]/research/publications"
- "/[locale]/research/[slug]"

Support:

- Research articles.
- Technical publications.
- Research summaries.
- Publication metadata.
- Related articles.

FR-005 — Technology

Routes:

- "/[locale]/technology"
- "/[locale]/technology/engineering"
- "/[locale]/technology/infrastructure"

Content must describe actual engineering approaches and technologies. Do not claim infrastructure or capabilities that have not been implemented.

FR-006 — Developer Portal

Routes:

- "/[locale]/developers"
- "/[locale]/developers/api"
- "/[locale]/developers/sdk"
- "/[locale]/developers/documentation"
- "/[locale]/developers/resources"

Requirements:

- Provide clear developer navigation.
- Link to actual documentation and repositories.
- Distinguish available features from planned features.
- Never fabricate SDKs, APIs, endpoints, or integrations.

FR-007 — Company Information

Routes:

- "/[locale]/company"
- "/[locale]/company/about"
- "/[locale]/company/mission"
- "/[locale]/company/news"
- "/[locale]/company/news/[slug]"
- "/[locale]/company/contact"
- "/[locale]/company/careers"

Career pages may display an appropriate availability notice when no positions are open.

FR-008 — Legal Pages

Routes:

- "/[locale]/privacy"
- "/[locale]/terms"
- "/[locale]/security"
- "/[locale]/cookies"

Legal content must be accurate to the actual website's practices. Do not invent certifications, compliance status, or security guarantees.

FR-009 — Search

Route: "/[locale]/search"

Requirements:

- Search published content.
- Search titles, descriptions, and relevant content.
- Support localized results.
- Exclude drafts and unpublished content.
- Provide a useful empty state.
- Remain functional without a database.

FR-010 — Internationalization

Supported locales:

- "en" — English.
- "id" — Indonesian.

All primary navigation, interface labels, metadata, and published core pages must support both languages.

Do not use automatic machine translation as a substitute for reviewed content.

FR-011 — Theme

Support:

- Light.
- Dark.
- System preference.

Requirements:

- Persistent theme preference.
- No unnecessary flash during initial rendering.
- Consistent color contrast.
- All components must support both themes.

FR-012 — Responsive Design

Support:

- Mobile phones.
- Tablets.
- Laptops.
- Desktop screens.

Mobile navigation must be fully functional and keyboard accessible.

---

3. SOFTWARE ARCHITECTURE DOCUMENT (SAD)

3.1 Architectural Decisions

The following decisions are final for version 1.0.0.

Area| Decision
Framework| Next.js App Router
Language| TypeScript
UI| React
Styling| Tailwind CSS
Animation| Motion, selectively
Icons| Lucide React
Content| Local MDX
Validation| Zod
Testing| Vitest + Testing Library
E2E| Playwright
Package manager| pnpm
Deployment| Vercel
Source control| GitHub
Database| Not required
CMS| Not required
Backend| Not required
Runtime| Node.js supported by selected Next.js version

Use stable, mutually compatible package versions. Do not blindly install the latest versions if they introduce compatibility issues.

3.2 Application Architecture

Use a modular monolithic Next.js application.

The application should be separated into:

1. Presentation layer.
2. Routing and localization layer.
3. Content access layer.
4. Content validation layer.
5. Shared utility layer.
6. Configuration layer.
7. Testing layer.

Avoid introducing unnecessary abstraction or infrastructure.

3.3 Rendering Strategy

Use static-first rendering.

Preferred:

- Static generation for published MDX pages.
- Server Components by default.
- Client Components only when interactivity requires them.
- Static metadata generation.
- Revalidation or redeployment when content changes.

Do not turn the entire application into a client-side application.

3.4 Internationalization Architecture

Use explicit locale prefixes:

- "/en/..."
- "/id/..."

The root route "/" must redirect to "/en" as the deterministic default.

The language selector must switch to the equivalent localized page when that translation exists.

If the equivalent translation does not exist, direct the visitor to the appropriate localized section or localized homepage. Never silently display the wrong language while claiming that the page is translated.

Set:

- Correct "lang" attribute.
- Locale-specific metadata.
- Canonical URLs.
- "hreflang" alternate links where translations exist.

Do not use browser language detection as a mandatory redirect mechanism. The visitor must retain control over language selection.

3.5 MDX Content Architecture

Use local MDX files stored in the repository.

Content must be separated by locale and content type.

Example:

"content/en/products/example.mdx"
"content/id/products/example.mdx"

Each content entry must have validated frontmatter.

Common fields:

- "title"
- "description"
- "slug"
- "published"
- "publishedAt"
- "updatedAt"
- "coverImage" (optional)
- "tags" (optional)

Additional fields may be defined for specific content types.

Requirements:

- Validate frontmatter using Zod.
- Exclude unpublished content from public queries.
- Validate unique slugs within their content type and locale.
- Reject invalid content during build or content validation.
- Do not execute arbitrary MDX from external user input.
- Keep content access behind reusable functions.

MDX is trusted repository content, not a user-generated content system.

3.6 Data and Database Policy

Version 1.0.0 uses repository-based content.

No database is required.

Do not introduce Supabase, PostgreSQL, Redis, or another database without an approved requirement.

If future functionality requires persistent user data or dynamic content, propose an architecture change with a documented reason.

3.7 Contact Architecture

Version 1.0.0 must provide accessible contact information.

A contact form may be implemented only if its delivery mechanism is configured and tested.

Preferred initial approach:

- Display an official contact email only when an actual address is supplied.
- Provide a mailto fallback when available.
- Do not pretend a form submission succeeded if no message was delivered.

If an email provider is introduced later:

- Keep credentials server-side.
- Validate inputs.
- Add rate limiting.
- Add abuse protection where appropriate.
- Never expose provider API keys in client bundles.

Do not invent a company email address.

3.8 Search Architecture

Implement a lightweight local content index generated from published MDX content.

Search must:

- Be locale-aware.
- Exclude unpublished entries.
- Avoid unnecessary external search services.
- Return links to actual content pages.

---

4. BRAND AND DESIGN SYSTEM

4.1 Visual Direction

Combine two design approaches:

Editorial corporate design

- Strong typography.
- Generous whitespace.
- Restrained layouts.
- Clear information hierarchy.
- Thoughtful content presentation.

Modern technology presentation

- Technical visual language.
- Structured grids.
- Subtle motion.
- Product-focused layouts.
- Carefully selected technical illustrations.

The result must look like a credible technology company website, not a generic AI landing page.

4.2 Design References

Use Anthropic for:

- Editorial restraint.
- Typography.
- Content hierarchy.
- Minimalist presentation.

Use OpenAI for:

- Technology communication.
- Product presentation.
- Structured navigation.
- Clear developer-facing information.

These are design references only. Do not reproduce proprietary layouts, assets, copy, or branding.

4.3 Color System

Initial design tokens:

Light:

- Background: "#F8F8F5"
- Surface: "#FFFFFF"
- Primary text: "#171717"
- Secondary text: "#666666"
- Border: "#E6E6E1"

Dark:

- Background: "#101113"
- Surface: "#181A1D"
- Primary text: "#F5F5F3"
- Secondary text: "#A5A7AC"
- Border: "#2A2D31"

Accent:

- Purple family, used selectively.
- Accent must not dominate the entire interface.

All colors must be implemented through semantic design tokens rather than scattered hardcoded values.

4.4 Typography

Use a modern sans-serif family such as Geist Sans.

Use Geist Mono for:

- Code.
- Technical identifiers.
- API examples.
- Engineering metadata.

Typography must remain readable on small mobile screens.

4.5 Layout

Requirements:

- Consistent spacing scale.
- Consistent container widths.
- Clear page hierarchy.
- Responsive grids.
- Controlled content line length.
- Consistent navigation and footer.

4.6 Motion

Use Motion selectively.

Allowed:

- Subtle entrance transitions.
- Navigation transitions.
- Hover feedback.
- Small interactive state changes.

Avoid:

- Excessive parallax.
- Unnecessary animated backgrounds.
- Heavy scroll animations.
- Animations that reduce readability.
- Motion that cannot respect reduced-motion preferences.

4.7 Brand Assets

Use only verified VaeltrixLabs or Vaeltrix brand assets.

Do not:

- Create fake official logos.
- Use unrelated stock logos.
- Invent product screenshots.
- Use placeholder assets as final company assets.

If an asset is unavailable, create a clearly documented placeholder or request the real asset.

---

5. CONTENT AND ROUTE ARCHITECTURE

5.1 Final Sitemap

All public routes are locale-prefixed.

Section| Route
Homepage| "/en", "/id"
Products| "/[locale]/products"
Product detail| "/[locale]/products/[slug]"
Research| "/[locale]/research"
Publications| "/[locale]/research/publications"
Research detail| "/[locale]/research/[slug]"
Technology| "/[locale]/technology"
Engineering| "/[locale]/technology/engineering"
Infrastructure| "/[locale]/technology/infrastructure"
Developers| "/[locale]/developers"
API| "/[locale]/developers/api"
SDK| "/[locale]/developers/sdk"
Documentation| "/[locale]/developers/documentation"
Resources| "/[locale]/developers/resources"
Company| "/[locale]/company"
About| "/[locale]/company/about"
Mission| "/[locale]/company/mission"
News| "/[locale]/company/news"
News detail| "/[locale]/company/news/[slug]"
Contact| "/[locale]/company/contact"
Careers| "/[locale]/company/careers"
Privacy| "/[locale]/privacy"
Terms| "/[locale]/terms"
Security| "/[locale]/security"
Cookies| "/[locale]/cookies"
Search| "/[locale]/search"

5.2 Navigation

Primary navigation:

- Products
- Research
- Technology
- Developers
- Company

Include:

- Language selector.
- Theme selector.
- Mobile navigation.
- Clear homepage link.

5.3 Homepage Structure

Recommended section order:

1. Hero.
2. Company introduction.
3. Products and ecosystem.
4. Research and exploration.
5. Engineering and technology.
6. Developer ecosystem.
7. News and announcements.
8. Company information.
9. Contact and footer.

The homepage must prioritize clarity over excessive content.

5.4 Content Governance

Every published claim must be verifiable.

Use these content states:

- Draft.
- Review.
- Published.
- Archived.

Never publish:

- Fake customer testimonials.
- Unsupported company statistics.
- Fabricated research.
- Unreleased product capabilities presented as available.
- Fake partnerships.
- Fake certifications.
- Fake employee or office information.

---

6. REPOSITORY STRUCTURE

Create a new, dedicated repository.

Suggested repository name:

"vaeltrixlabs-website"

The following is the target architecture, not a claim that these files already exist. Claude must create the project and verify every dependency and file.

vaeltrixlabs-website/
├── public/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   ├── logo/
│   ├── favicon.ico
│   ├── robots.txt
│   └── manifest.webmanifest
│
├── content/
│   ├── en/
│   │   ├── products/
│   │   ├── research/
│   │   ├── news/
│   │   └── pages/
│   └── id/
│       ├── products/
│       ├── research/
│       ├── news/
│       └── pages/
│
├── src/
│   ├── app/
│   │   ├── [locale]/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   ├── products/
│   │   │   ├── research/
│   │   │   ├── technology/
│   │   │   ├── developers/
│   │   │   ├── company/
│   │   │   ├── privacy/
│   │   │   ├── terms/
│   │   │   ├── security/
│   │   │   ├── cookies/
│   │   │   └── search/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── not-found.tsx
│   │   ├── sitemap.ts
│   │   └── robots.ts
│   │
│   ├── components/
│   │   ├── layout/
│   │   ├── navigation/
│   │   ├── sections/
│   │   ├── content/
│   │   ├── theme/
│   │   ├── localization/
│   │   ├── search/
│   │   └── ui/
│   │
│   ├── config/
│   ├── content/
│   ├── hooks/
│   ├── lib/
│   │   ├── mdx/
│   │   ├── seo/
│   │   ├── localization/
│   │   ├── search/
│   │   └── utils/
│   ├── styles/
│   └── types/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── CONTENT-GUIDE.md
│   ├── DEPLOYMENT.md
│   └── SECURITY.md
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── .env.example
├── .gitignore
├── .npmrc
├── .nvmrc
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── pnpm-lock.yaml
├── postcss.config.mjs
├── README.md
├── tsconfig.json
└── vitest.config.ts

Implementation rules:

- Do not create empty folders just to match the diagram.
- Do not create unnecessary files.
- Add configuration files only when required by the selected dependencies.
- Preserve the architectural separation.
- Update this structure when an approved architectural change requires it.

---

7. ENVIRONMENT CONFIGURATION

7.1 Domain Strategy

Temporary deployment target:

"https://vaeltrixlabs.vercel.app"

Official custom domain:
UNDECIDED

Do not assume that "vaeltrixlabs.com" or any other custom domain is registered or owned.

7.2 Environment Example

Create ".env.example":

# Application
NEXT_PUBLIC_SITE_URL=https://vaeltrixlabs.vercel.app
NEXT_PUBLIC_SITE_NAME=VaeltrixLabs
NEXT_PUBLIC_DEFAULT_LOCALE=en

# Contact
CONTACT_EMAIL=

# Optional analytics
NEXT_PUBLIC_ANALYTICS_ID=

# Optional email provider
EMAIL_PROVIDER_API_KEY=

# Optional abuse protection
TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=

Rules:

- Optional variables must remain optional.
- Do not require unused environment variables during builds.
- Never commit ".env.local" or actual secrets.
- Never expose secret values through "NEXT_PUBLIC_" variables.
- Update ".env.example" whenever configuration requirements change.

If a feature is not implemented, its environment variables must not become mandatory.

---

8. SECURITY REQUIREMENTS

8.1 General Security

- Use supported dependency versions.
- Validate external inputs.
- Avoid unsafe HTML rendering.
- Avoid arbitrary remote MDX execution.
- Keep server-only logic separate from client components.
- Do not expose environment secrets.
- Apply appropriate HTTP security headers.
- Avoid unnecessary third-party scripts.

8.2 Content Security

- Treat repository MDX as trusted source-controlled content.
- Do not accept arbitrary public MDX uploads.
- Validate frontmatter.
- Restrict image sources where practical.
- Prevent unsafe external URL handling.

8.3 HTTP Security

Configure appropriate:

- Content Security Policy.
- Strict-Transport-Security when served over HTTPS.
- X-Content-Type-Options.
- Referrer-Policy.
- Permissions-Policy.

CSP must be compatible with actual application requirements. Do not deploy a policy that silently breaks the site.

8.4 Privacy

- Do not collect unnecessary personal data.
- Do not add analytics without an approved implementation.
- Disclose actual third-party services.
- Keep privacy and cookie statements aligned with the deployed website.

8.5 Dependency Security

- Run dependency audits.
- Review new packages.
- Avoid abandoned libraries.
- Keep the dependency footprint reasonable.

---

9. CODING CONVENTIONS

9.1 TypeScript

- Strict TypeScript mode.
- Avoid "any".
- Prefer explicit types for public interfaces.
- Validate untrusted data at runtime.
- Avoid duplicated type definitions.

9.2 React and Next.js

- Prefer Server Components.
- Use Client Components only when necessary.
- Avoid unnecessary global state.
- Use semantic HTML.
- Keep components focused.
- Avoid oversized components that combine unrelated responsibilities.

9.3 Styling

- Use Tailwind CSS consistently.
- Use shared design tokens.
- Avoid repeated arbitrary values.
- Support both themes.
- Avoid excessive CSS overrides.

9.4 Naming

- Components: PascalCase.
- Hooks: "useSomething".
- Functions and variables: camelCase.
- Constants: UPPER_SNAKE_CASE where appropriate.
- Routes: lowercase.
- Content slugs: lowercase and hyphen-separated.

9.5 Code Quality

Every implementation must:

- Be functional.
- Be maintainable.
- Be type-safe.
- Have clear responsibilities.
- Avoid unnecessary dependencies.
- Include tests where appropriate.

No fake implementations, decorative-only controls, or misleading UI states.

---

10. IMPLEMENTATION ROADMAP

Phase 01 — Repository and Foundation

- Create new GitHub repository.
- Initialize Next.js App Router.
- Configure TypeScript.
- Configure Tailwind CSS.
- Configure pnpm.
- Configure linting and formatting.
- Create ".env.example".
- Establish the initial application structure.
- Configure CI.

Phase 02 — Brand and Design System

- Implement design tokens.
- Implement typography.
- Implement responsive container system.
- Implement light and dark themes.
- Implement shared UI components.
- Establish navigation and footer foundations.

Phase 03 — Internationalization

- Implement "/en" and "/id".
- Implement localized routing.
- Implement language switching.
- Implement locale-specific metadata.
- Implement translation fallback behavior.

Phase 04 — Homepage

- Build homepage sections.
- Integrate verified brand assets.
- Implement responsive layouts.
- Implement motion where justified.
- Verify both themes and locales.

Phase 05 — Content Architecture

- Implement MDX processing.
- Implement Zod frontmatter validation.
- Implement content access functions.
- Implement product pages.
- Implement research pages.
- Implement news pages.
- Implement company content pages.

Phase 06 — Developer and Legal Pages

- Implement developer portal.
- Implement API and SDK information pages.
- Implement documentation links.
- Implement legal pages.
- Verify every external link.

Phase 07 — Search and SEO

- Implement local content search.
- Implement metadata.
- Implement canonical URLs.
- Implement sitemap.
- Implement robots rules.
- Implement Open Graph metadata.
- Implement structured data only where accurate.

Phase 08 — Quality Assurance

- Type checking.
- Linting.
- Unit tests.
- Integration tests.
- E2E tests.
- Accessibility checks.
- Mobile testing.
- Performance testing.
- Security review.

Phase 09 — Deployment

- Connect repository to Vercel.
- Configure environment variables.
- Configure production deployment.
- Verify deployment domain.
- Verify redirects and metadata.
- Verify all routes.
- Verify production behavior.

Phase 10 — Release

- Final content review.
- Final security review.
- Final responsive review.
- Verify English and Indonesian pages.
- Verify Light and Dark themes.
- Publish version 1.0.0.

---

11. QUALITY ASSURANCE

11.1 Functional Testing

Verify:

- All navigation links.
- All internal routes.
- Language switching.
- Theme switching.
- Search behavior.
- MDX rendering.
- Draft exclusion.
- Missing content handling.
- Contact links.
- Mobile navigation.

11.2 Accessibility

Target WCAG 2.2 AA where practical.

Verify:

- Keyboard navigation.
- Visible focus states.
- Semantic landmarks.
- Form labels.
- Accessible names.
- Color contrast.
- Reduced motion.
- Screen reader compatibility.

11.3 Performance

Targets:

- LCP: <= 2.5 seconds.
- INP: <= 200 milliseconds.
- CLS: <= 0.1.
- Lighthouse performance: target 90+.

These are performance goals, not guaranteed results. Measure actual production performance before making claims.

11.4 Browser Testing

Test:

- Chromium-based browsers.
- Firefox.
- Safari where available.
- Android mobile browsers.
- Responsive layouts at common viewport sizes.

11.5 Build Validation

Before release, require:

- Successful production build.
- Successful type checking.
- Successful linting.
- Passing critical tests.
- No broken internal links.
- No missing production assets.
- No exposed secrets.

---

12. DEPLOYMENT AND OPERATIONS

12.1 Deployment Platform

Vercel is the deployment platform for version 1.0.0.

Repository must be connected to the appropriate Vercel project.

12.2 Deployment Domain

Temporary:

"vaeltrixlabs.vercel.app"

The custom domain decision remains open.

The architecture must allow a future custom domain without requiring route restructuring.

12.3 Deployment Workflow

Recommended:

- Pull requests use preview deployments.
- Main branch deploys to production.
- CI checks run before merge.
- Production environment variables are configured in Vercel.
- Rollback uses Vercel deployment history.

12.4 Operational Simplicity

Do not introduce:

- Docker.
- Kubernetes.
- Separate backend services.
- Database infrastructure.
- Redis.
- Message queues.

These are outside the approved version 1.0.0 architecture.

---

13. ACCEPTANCE CRITERIA

Version 1.0.0 is acceptable only when all critical criteria are met.

Product

- [ ] Company identity is clear.
- [ ] VaeltrixLabs is presented as the parent company.
- [ ] VaeltrixAI is represented as one product in the ecosystem.
- [ ] No fabricated company claims.
- [ ] All required sections exist.

Architecture

- [ ] Next.js App Router works.
- [ ] TypeScript strict mode works.
- [ ] MDX content pipeline works.
- [ ] Zod validation works.
- [ ] English and Indonesian routing works.
- [ ] Light and Dark themes work.
- [ ] Search works without a database.

UX

- [ ] Desktop layout works.
- [ ] Mobile layout works.
- [ ] Navigation works.
- [ ] Language switching works.
- [ ] Theme switching works.
- [ ] Keyboard navigation works.
- [ ] No critical accessibility issues.

SEO

- [ ] Metadata exists.
- [ ] Canonical URLs are correct.
- [ ] Sitemap is generated.
- [ ] Robots rules are correct.
- [ ] Open Graph metadata exists.
- [ ] Language alternates are correct.

Security

- [ ] No exposed secrets.
- [ ] No unsafe public MDX execution.
- [ ] Security headers are configured.
- [ ] Dependencies are reviewed.
- [ ] Privacy disclosures reflect actual behavior.

Deployment

- [ ] Vercel production deployment succeeds.
- [ ] Temporary deployment domain works.
- [ ] All critical routes return correctly.
- [ ] Production assets load.
- [ ] Production build succeeds.

---

14. AI CODING AGENT INSTRUCTIONS

This section is mandatory for Claude or any other coding agent implementing the project.

14.1 Source of Truth

This document is the authoritative engineering specification for the project.

When implementation decisions conflict with this document:

1. Identify the conflict.
2. Explain the technical implications.
3. Propose a solution.
4. Wait for approval if the change affects scope, architecture, security, or product behavior.

Do not silently override approved decisions.

14.2 Repository Inspection

Before implementation:

1. Inspect the actual repository.
2. Confirm whether it is empty or contains existing files.
3. Inspect existing configuration.
4. Identify package manager and runtime compatibility.
5. Identify deployment constraints.
6. Check existing brand assets.
7. Report discrepancies between the repository and this specification.

Do not assume files exist simply because they appear in the proposed directory tree.

14.3 Implementation Rules

- Implement real functionality.
- Do not create fake controls.
- Do not use placeholder data as real company information.
- Do not fabricate APIs or products.
- Do not introduce unnecessary infrastructure.
- Do not silently omit required functionality.
- Do not rewrite unrelated project files.
- Do not remove existing work without justification.
- Keep changes modular.
- Maintain TypeScript safety.
- Test each major phase.

14.4 Approval Workflow

Use this workflow:

1. Assessment.
2. Implementation plan.
3. Risk and dependency review.
4. User approval.
5. Implementation.
6. Testing.
7. Implementation report.
8. Next phase approval.

Do not automatically implement all phases in one uncontrolled operation.

14.5 Phase Reporting

After each phase, report:

- What was implemented.
- Files created.
- Files modified.
- Dependencies added.
- Tests executed.
- Test results.
- Known issues.
- Remaining work.
- Security implications.
- Recommended next step.

14.6 Device and Environment Constraints

The project owner primarily works from Android and browser-based development environments.

Therefore:

- Keep setup instructions copy-paste friendly.
- Avoid requiring a desktop-only workflow.
- Prefer browser-accessible deployment operations.
- Avoid unnecessary local resource consumption.
- Do not require Docker for this project.
- Explain commands and the directory where they must be executed.

---

15. CHANGE MANAGEMENT

15.1 Versioning

Use semantic versioning for application releases.

This document starts at "1.0.0".

15.2 Architectural Changes

Any proposed change to:

- Framework.
- Routing architecture.
- Content architecture.
- Deployment platform.
- Database requirements.
- Authentication.
- External services.
- Security model.

Must include a written rationale and impact assessment.

15.3 Future Scope

Possible future improvements:

- Dedicated CMS.
- Advanced developer portal.
- API playground.
- Research publication system.
- Product documentation platform.
- Additional languages.
- Dynamic contact infrastructure.
- More advanced search.

These are not automatically included in version 1.0.0.

---

FINAL ENGINEERING DECISION RECORD

Decision| Final Value
Project| VaeltrixLabs Official Website
Specification| 1.0.0
Domain| Undecided
Temporary deployment| "vaeltrixlabs.vercel.app"
Repository| New
Framework| Next.js App Router
Language| TypeScript
Styling| Tailwind CSS
Content| Local MDX
Localization| English + Indonesian
Locale routes| "/en" and "/id"
Default route| "/" redirects to "/en"
Theme| Light + Dark + System
Database| None
CMS| None
Backend| None
Deployment| Vercel
Package manager| pnpm
Rendering| Static-first
Architecture| Modular monolithic Next.js application

Document status: FINAL — VERSION 1.0.0

This document is the approved baseline for implementation. Any material deviation requires an explicit change proposal and approval.