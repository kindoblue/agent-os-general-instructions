# Tech Stack

## Context

Global tech stack defaults for Agent OS projects, overridable in project-specific `.agent-os/product/tech-stack.md`.

- App Framework: Angular 18+ (standalone APIs, Signals)
- Language: TypeScript 5.5+
- Node Version: 22 LTS
- Package Manager: npm
- Build Tool: Angular CLI with Vite builder
- Import Strategy: ES modules
- Routing: Angular Router
- State Management: Angular Signals by default; NgRx 17+ for complex state
- Forms: Reactive Forms
- HTTP Client: Angular HttpClient
- SSR/SSG: Angular Universal (optional)
- CSS Framework: TailwindCSS 4.0+
- UI Components: Angular Material 18+ and CDK
- UI Installation: Via npm packages
- Font Provider: Google Fonts
- Font Loading: Self-hosted for performance
- Icons: Lucide Angular components
- Application Hosting: Hetzner Cloud
- Hosting Region: Primary region based on user base
- Asset Storage: Amazon S3 (if needed)
- CDN: CloudFront or Cloudflare
- Asset Access: Private with signed URLs
- CI/CD Platform: GitHub Actions
- CI/CD Trigger: Push to main/staging branches
- Tests: Unit — Jest; E2E — Playwright; run before deployment
- Linting & Formatting: ESLint and Prettier
- Environments: Angular environment files with runtime configuration
- Production Environment: main branch
- Staging Environment: staging branch
