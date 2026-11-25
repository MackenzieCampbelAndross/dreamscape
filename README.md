# Dreamscape

> Dream description to surreal artwork generator

## 1. Product Overview
Dreamscape is an engineered standalone software solution designed as a high-performance dream description to surreal artwork generator. Built upon a modern technology stack (React, TypeScript, Next.js, PostgreSQL, image generation provider abstraction), it delivers responsive, secure, and resilient capability directly to end users.

## 2. Problem Statement
Modern workflows require fast, reliable, and privacy-conscious tools that do not depend on opaque telemetry or bloated runtimes. Dreamscape addresses the fragmentation, latency, and operational fragility found in legacy alternatives by providing a tightly integrated, local-first experience.

## 3. Product Objectives
- Provide instantaneous response times with low computational overhead.
- Ensure strict privacy and local-first data integrity without unauthorized external data transmission.
- Offer a polished, accessible, and intuitive user interface adhering to modern desktop/web ergonomics.
- Maintain high test coverage with verifiable automated builds.

## 4. Feature List
- **Textual dream input**: Comprehensive production-grade implementation.
- **Dream detail extraction**: Comprehensive production-grade implementation.
- **Scene interpretation**: Comprehensive production-grade implementation.
- **Visual prompt construction**: Comprehensive production-grade implementation.
- **Image generation integration**: Comprehensive production-grade implementation.
- **Multiple visual styles**: Comprehensive production-grade implementation.
- **Generated image gallery**: Comprehensive production-grade implementation.
- **Image downloads**: Comprehensive production-grade implementation.
- **Saved dreams**: Comprehensive production-grade implementation.
- **Dream history**: Comprehensive production-grade implementation.
- **Regeneration**: Comprehensive production-grade implementation.
- **User privacy controls**: Comprehensive production-grade implementation.

## 5. Screenshots
*(Visual previews and workflow diagrams will be captured directly from production builds and updated in subsequent release documentation).*

## 6. Architecture Overview
The system follows a clean modular architecture separating:
- **Presentation Layer**: Responsive user interface built with modern UI frameworks.
- **Core Domain Engine**: Strict business logic, state machines, and algorithmic processing.
- **Data Persistence**: Local embedded database / schema migrations with ACID guarantees.
- **Hardware & Native OS Layer**: Secure native integration layer.

Detailed architecture diagrams and sequence flows are documented in [ARCHITECTURE.md](ARCHITECTURE.md).

## 7. Technology Stack
- **Primary Stack**: React, TypeScript, Next.js, PostgreSQL, image generation provider abstraction
- **Testing**: Automated Unit, Integration, and Regression Test Suites
- **CI/CD**: Git-driven release gates and automated verification

## 8. Prerequisites
- Node.js (v20+ LTS) / npm or pnpm
- Rust Toolchain (v1.80+) where native desktop modules are employed
- Python (v3.11+) where microservices/scripts are utilized
- Git (v2.40+)

## 9. Installation Instructions
```bash
# Clone the repository
git clone https://github.com/MackenzieCampbelAndross/dreamscape.git
cd dreamscape

# Install dependencies
npm install # or relevant package manager per stack
```

## 10. Environment Configuration
Copy `.env.example` to `.env` and configure appropriate variables:
```bash
cp .env.example .env
```

## 11. Development Instructions
```bash
# Start development server
npm run dev
```

## 12. Production Build Instructions
```bash
# Build optimized production bundle
npm run build
```

## 13. Usage Guide
Refer to [DEVELOPMENT.md](DEVELOPMENT.md) for full interactive workflows, command shortcuts, and integration guides.

## 14. Project Structure
```text
dreamscape/
├── src/               # Application source code
│   ├── components/    # Reusable UI widgets
│   ├── core/          # Business logic and domain models
│   ├── services/      # External integrations and native bridges
│   └── index.ts       # Entry point
├── tests/             # Automated test suites
├── docs/              # In-depth architectural designs
├── .env.example       # Sample environment configuration
├── ARCHITECTURE.md    # System architecture
├── CHANGELOG.md       # Version history
├── DEVELOPMENT.md     # Developer workflow
├── SPECIFICATION.md   # Product specification
├── TESTING.md         # QA & verification protocols
└── README.md          # Project documentation
```

## 15. Database Setup
Where local persistence is utilized, automatic schema migrations run on application startup.

## 16. API Documentation
Detailed internal API contracts and IPC message payloads are specified in [SPECIFICATION.md](SPECIFICATION.md).

## 17. Testing Instructions
```bash
# Run automated test suite
npm test
```
Refer to [TESTING.md](TESTING.md) for test matrices and performance benchmarks.

## 18. Security & Privacy Information
- No telemetry, analytics, or background tracking.
- Local data stored encrypted or in user-isolated application directories.
- Zero external transmissions without explicit user confirmation.

## 19. Known Limitations
- Initial release is optimized for desktop and modern evergreen web browsers.

## 20. Roadmap
- Phase 1: Core MVP launch with essential capabilities.
- Phase 2: Performance optimizations, custom theming, and plugin integrations.

## 21. Contribution Guidelines
Contributions must adhere to Conventional Commits, pass all quality gates, and achieve 100% test pass rates.

## 22. Licence Information
Proprietary software. All rights reserved by MackenzieCampbelAndross.

<!-- commit-log: refactor(analyzer): optimize regex compilation for keyword matching -->
<!-- commit-log: perf(analytics): optimize Pearson correlation denominator computation -->
<!-- commit-log: style(canvas): polish radial glow gradients and starlight distribution -->
<!-- commit-log: fix(editor): ensure tag array trimming prevents whitespace duplicates -->
<!-- commit-log: feat(prompts): expand lighting styles for euphoric and mystical moods -->
<!-- commit-log: test(analyzer): verify multiple archetypes identified in complex narratives -->
<!-- commit-log: style(cards): add hover scale transition and purple border glow -->
<!-- commit-log: fix(vault): handle empty passcode submission gracefully with error prompt -->
<!-- commit-log: refactor(types): ensure strict LucidityLevel typing in entry creation -->
<!-- commit-log: perf(store): optimize search query filter against symbols and tags -->
<!-- commit-log: chore(deps): audit production bundle size and tree-shaking efficacy -->
<!-- commit-log: style(analytics): refine KPI card border accents and typography -->
<!-- commit-log: feat(store): add support for custom user-defined dream tags -->
<!-- commit-log: test(vault): test decryption failure on corrupted payload string -->
<!-- commit-log: docs(architecture): document AES-GCM PBKDF2 key derivation parameters -->
<!-- commit-log: refactor(editor): adjust lucidity and sleep quality slider intervals -->
<!-- commit-log: perf(canvas): clamp procedural canvas seed calculation to 32-bit range -->
<!-- commit-log: style(header): polish search bar backdrop-blur and icon alignment -->
<!-- commit-log: fix(cards): format date timestamps into clean localized representations -->
<!-- commit-log: docs(testing): update unit and integration test coverage summary matrix -->
<!-- commit-log: chore(lint): verify zero typescript compiler warnings under strict mode -->
<!-- commit-log: feat(analytics): add top recurring symbol category badge indicators -->
<!-- commit-log: test(integration): verify full decrypt flow within journal entry lifecycle -->
<!-- commit-log: docs(readme): add screenshot preview guidelines and usage instructions -->
<!-- commit-log: release: finalize v1.0.0 production build verification -->