# Timmothy Jones

I’m a full-stack and AI systems engineer in Dallas–Fort Worth. I build the whole product: the customer experience, business rules, backend, data, testing, deployment and the controls around AI.

The strongest proof of my work is not a tutorial project. It is the software I own and operate for real businesses.

## Products and businesses I own

### [ClaimGuard](https://sitesbynu.com/work/claimguard)

A live freight-claims recovery and document-workflow product. I built the customer intake, evidence handling, document generation, staff console and the AI-assisted review flows. AI can extract and draft, but people confirm the facts and decide what gets sent.

**What this demonstrates:** turning a complicated service into a usable product, protecting customer documents, keeping AI behind review boundaries and operating a production application over time.

### [J Kiss LLC](https://www.jkissllc.com) + Operion

J Kiss is my Dallas–Fort Worth box-truck service business. Operion is the operations system I built to run it: estimates, booking and deposits, dispatch, customer updates, crew workflows, payments and reporting.

The photo-estimate feature uses AI to describe what it sees. A separate rules-based pricing system decides whether a price is safe to show. When confidence is not good enough, the job goes to a person instead of presenting a guess as a quote.

**What this demonstrates:** building software around a real operating business, handling money and scheduling, designing for retries and failures, and using AI without giving it control of business decisions.

### [Sites by Nu](https://sitesbynu.com)

My web and business-systems studio. The public site includes project case studies, a guided website planner, inquiries and booking. Behind it is the private workspace I use for leads, clients, invoices, reports and first-party analytics.

**What this demonstrates:** owning the full path from discovery and design through development, launch and ongoing support.

## Client systems

### Maximum Tax Solutions client portal

A secure client portal and staff back office for a tax-preparation firm, deployed on AWS serverless: CloudFront with AWS WAF, API Gateway, Lambda, Aurora Serverless PostgreSQL, KMS-encrypted S3 with malware scanning on every upload, and Cognito with required MFA. All of the infrastructure is defined in Terraform, and the application ships as a Docker image. Client intake opens after the launch security review.

**What this demonstrates:** designing for sensitive financial documents, infrastructure as code, and right-sizing cloud cost to a seasonal business.

The production repositories stay private because they contain customer workflows, internal operating details and security-sensitive architecture. I can demonstrate the live products and walk through the engineering decisions. The public repositories below provide clean, reviewable code without exposing customer or business data.

## Public engineering work

### [Full-Stack Service Platform](https://github.com/ratchetnu/fullstack-service-platform)

A complete booking and operations application with a customer flow, staff workspace, PostgreSQL transactions, concurrency controls, browser tests and CI.

### [Safe RAG Reference](https://github.com/ratchetnu/safe-rag-reference)

A retrieval system with hybrid search, tenant isolation, validated citations, prompt-injection defenses and deterministic safety evaluation. The repository clearly separates the real implementation from its offline model stand-ins.

### [AI Engineering Golden Path](https://github.com/ratchetnu/ai-engineering-golden-path)

A working example of how I review AI-assisted code: architecture checks, tests, dependency policy, secret scanning, human approval and release-readiness evidence.

## How I work

- I start with the business problem and work backward into the software.
- I build across the interface, server, data and deployment instead of treating them as separate handoffs.
- I use AI coding agents heavily, but I own the requirements, architecture, review and production decisions.
- I verify behavior with tests, real user flows and deployment checks—not just whether the code compiles.
- I label what is live, staged, experimental or proposed, and I keep synthetic measurements separate from production results.

## Core tools

TypeScript · JavaScript · React · Next.js · Python · PostgreSQL · SQL · Redis · Supabase · Neon · GitHub Actions · Docker · AWS · Terraform · Playwright · Vitest · Vercel

## Contact and portfolio

- Portfolio: [sitesbynu.com](https://sitesbynu.com)
- GitHub: [github.com/ratchetnu](https://github.com/ratchetnu)
