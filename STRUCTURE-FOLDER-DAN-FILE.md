
vaeltrixlabs-website/
│
├── public/
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── apple-touch-icon.png
│   ├── manifest.json
│   ├── robots.txt
│   ├── logo/
│   │   ├── vaeltrixlabs-logo.svg
│   │   ├── vaeltrixlabs-mark.svg
│   │   ├── vaeltrixlabs-wordmark.svg
│   │   └── vaeltrixlabs-logo-white.svg
│   ├── images/
│   │   ├── hero/
│   │   ├── products/
│   │   ├── research/
│   │   ├── company/
│   │   └── og/
│   └── fonts/
│
├── src/
│   │
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   ├── not-found.tsx
│   │   ├── error.tsx
│   │   ├── loading.tsx
│   │   ├── sitemap.ts
│   │   ├── robots.ts
│   │   │
│   │   ├── (marketing)/
│   │   │   ├── products/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   ├── research/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── publications/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   ├── technology/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── engineering/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── infrastructure/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   ├── developers/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── api/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── sdk/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── documentation/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── resources/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   ├── company/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── about/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── mission/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── news/
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   └── [slug]/
│   │   │   │   │       └── page.tsx
│   │   │   │   ├── contact/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── careers/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   ├── search/
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── privacy/
│   │   │   │   └── page.tsx
│   │   │   ├── terms/
│   │   │   │   └── page.tsx
│   │   │   ├── security/
│   │   │   │   └── page.tsx
│   │   │   └── cookies/
│   │   │       └── page.tsx
│   │   │
│   │   └── api/
│   │       ├── contact/
│   │       │   └── route.ts
│   │       └── search/
│   │           └── route.ts
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── navbar.tsx
│   │   │   ├── footer.tsx
│   │   │   ├── mobile-menu.tsx
│   │   │   ├── navigation-menu.tsx
│   │   │   └── announcement-bar.tsx
│   │   │
│   │   ├── sections/
│   │   │   ├── hero-section.tsx
│   │   │   ├── approach-section.tsx
│   │   │   ├── products-section.tsx
│   │   │   ├── research-section.tsx
│   │   │   ├── technology-section.tsx
│   │   │   ├── developers-section.tsx
│   │   │   ├── news-section.tsx
│   │   │   └── contact-section.tsx
│   │   │
│   │   ├── products/
│   │   │   ├── product-card.tsx
│   │   │   ├── product-grid.tsx
│   │   │   └── product-detail.tsx
│   │   │
│   │   ├── research/
│   │   │   ├── article-card.tsx
│   │   │   └── publication-card.tsx
│   │   │
│   │   ├── news/
│   │   │   ├── news-card.tsx
│   │   │   └── news-list.tsx
│   │   │
│   │   ├── ui/
│   │   │   ├── button.tsx
│   │   │   ├── container.tsx
│   │   │   ├── section-heading.tsx
│   │   │   ├── theme-toggle.tsx
│   │   │   ├── theme-provider.tsx
│   │   │   ├── breadcrumb.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── input.tsx
│   │   │   ├── textarea.tsx
│   │   │   └── skeleton.tsx
│   │   │
│   │   └── providers/
│   │       └── motion-provider.tsx
│   │
│   ├── content/
│   │   ├── products/
│   │   │   └── vaeltrix-ai.mdx
│   │   ├── research/
│   │   ├── publications/
│   │   └── news/
│   │
│   ├── config/
│   │   ├── site.ts
│   │   ├── navigation.ts
│   │   ├── products.ts
│   │   ├── social.ts
│   │   └── metadata.ts
│   │
│   ├── lib/
│   │   ├── content.ts
│   │   ├── mdx.ts
│   │   ├── metadata.ts
│   │   ├── seo.ts
│   │   ├── search.ts
│   │   ├── email.ts
│   │   ├── validation.ts
│   │   └── utils.ts
│   │
│   ├── hooks/
│   │   ├── use-mobile-menu.ts
│   │   └── use-theme.ts
│   │
│   ├── types/
│   │   ├── product.ts
│   │   ├── research.ts
│   │   ├── news.ts
│   │   ├── navigation.ts
│   │   └── contact.ts
│   │
│   └── styles/
│       ├── tokens.css
│       └── animations.css
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DESIGN-SYSTEM.md
│   ├── CONTENT-GUIDE.md
│   ├── SEO.md
│   ├── SECURITY.md
│   └── DEPLOYMENT.md
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy-check.yml
│
├── .env.example
├── .gitignore
├── .prettierrc
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── pnpm-lock.yaml
├── postcss.config.mjs
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
└── README.md
