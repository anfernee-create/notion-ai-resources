# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Fixed
- Four paths in `docs/best-practices/` were folders holding a file of the same name (`writing-prompts.md`, `workflow-optimization.md`, `database-setup.md`, `team-collaboration.md`). Each is now a proper file at the same path, so the README's Best Practices links work.
- Legacy nested `api/api-overview.md/` and `api/authentication.md/` folders removed. Their unique content was kept as a marked supplemental section in `api/documentation/api-overview.md` and `api/documentation/authentication.md`.
- Broken internal links in `use-cases/advanced/`, `resources/learning/`, `docs/getting-started/introduction.md` and `api/documentation/authentication.md`
- Table-of-contents anchors in `README.md`, `CONTRIBUTING.md`, `guides/database-optimization.md`, `guides/getting-started-solopreneurs.md`, `integrations/zapier-workflows.md`, `templates/email-templates-collection.md` and `docs/best-practices/prompt-engineering.md`
- Placeholder lines in `templates/business/client-portal.md` that Markdown parsed as link definitions
- Garbled characters in `LINK-AUDIT-REPORT.md`
- Removed a duplicated `[1.0.0]` block from this changelog

### Changed
- Merged `Templates/`, `Resources/`, `Guides/` and `AI-Integrations/` into `templates/`, `resources/`, `guides/` and `integrations/`. See `LINK-AUDIT-REPORT.md` for the old and new paths.
- `README.md`: prompt and template counts now match the files in `prompts/` and `templates/`. GitHub Discussions links now point to GitHub Issues. Last Updated changed to October 2026.
- GitHub Discussions links across the docs now point to GitHub Issues

### Added
- `.github/workflows/link-check.yml`: on every push to `main` and every pull request, internal links and anchors are checked (blocking) and external links are checked (warning only)
- `SECURITY.md`, `CODE_OF_CONDUCT.md`, issue templates and a pull request template
- `.gitignore`, `.env.example`, `requirements.txt` and `package.json` for the API examples

---

## [1.3.0] - 2026-04-13

### Fixed
- **Critical:** Removed wrongly-structured `pricing-plans.md` directory (was nested as `docs/getting-started/pricing-plans.md/pricing-plans.md`)
- **Critical:** Recreated `docs/getting-started/pricing-plans.md` as a proper file at the correct path

### Added
- Advanced tutorials: `tutorials/advanced/ai-agent-development.md`
- Advanced tutorials: `tutorials/advanced/mcp-server-setup.md`
- Advanced tutorials: `tutorials/advanced/complex-automations.md`
- Beginner tutorials: `tutorials/beginner/first-ai-prompt.md`
- Beginner tutorials: `tutorials/beginner/database-setup.md`
- Intermediate tutorials: `tutorials/intermediate/advanced-prompts.md`
- Intermediate tutorials: `tutorials/intermediate/custom-workflows.md`
- Intermediate tutorials: `tutorials/intermediate/api-integration.md`

### Updated
- `docs/getting-started/pricing-plans.md`: Completely rewrote with accurate 2025-2026 pricing (Notion AI is now included in paid plans, not credit-based add-on)
- `README.md`: Updated Last Updated date to April 2026, replaced static stats placeholder with live badge shields
- `CHANGELOG.md`: Added entries for all work done since v1.0.0 launch
- `LINK-AUDIT-REPORT.md`: Updated to reflect current repository status

---

## [1.2.0] - 2025-12-17

### Added
- `api/documentation/` directory with api-overview.md, authentication.md, and endpoints-reference.md
- `api/authentication.md` - Comprehensive Notion API authentication and security guide
- `resources/learning/case-studies.md` - Notion AI case studies documentation
- `integrations/connectors/github-connector.md` - GitHub connector integration guide
- `integrations/automation-platforms/zapier-integration.md` - Comprehensive Zapier automation guide

### Fixed
- Removed broken Community Guidelines link from `resources/community/`

---

## [1.1.0] - 2025-11-17

### Added
- `docs/features/ai-agents.md` - Comprehensive Notion AI Agents documentation (Notion 3.0)
- `docs/features/ai-chat.md` - AI Chat and Q&A documentation
- `docs/features/ai-connectors.md` - AI Connectors documentation
- `docs/features/ai-database-properties.md` - Database AI Properties documentation
- `docs/features/ai-meeting-notes.md` - AI Meeting Notes documentation
- `docs/features/core-features.md` - Comprehensive core features overview
- `docs/best-practices/database-setup.md` - Database setup best practices
- `docs/best-practices/team-collaboration.md` - Team collaboration guide
- `docs/best-practices/workflow-optimization.md` - Workflow optimization guide
- `docs/best-practices/writing-prompts.md` - AI prompt writing best practices
- `docs/getting-started/pricing-plans.md` - Pricing plans documentation
- `api/examples/go/` - Go API examples
- `api/examples/ruby/` - Ruby API examples
- `api/examples/php/notion-ai-client.php` - PHP client example
- `integrations/zapier-setup.md` and `zapier-workflows.md` - Zapier integration guides
- `automations/` directory with email-notifications.md and comprehensive automation guides
- Use cases: agency client management, freelancer workflows
- Prompts: marketing prompts collection, personal development prompts

---

## [1.0.0] - 2025-11-08

### Added
- Initial comprehensive repository launch
- 6 Templates: Kanban Board, Habit Tracker, CRM System, Knowledge Base, Content Calendar, Task Manager
- 3 Prompt Collections: Database optimization, task management, summarization
- 4 API Examples: JavaScript, Python, PHP CRUD operations
- 2 Tutorials: Beginner and intermediate database tutorials
- 2 Use Cases: Startup toolkit and student study planner
- Zapier integration guide
- Comprehensive prompt engineering guide
- Contributing guidelines and MIT License
- README with full documentation

### Documentation
- `docs/getting-started/introduction.md` - Introduction to Notion AI
- `docs/getting-started/setup-guide.md` - Setup guide
- `docs/getting-started/quick-start.md` - 5-minute quick start guide
- `docs/best-practices/prompt-engineering.md` - Prompt engineering guide
- Resources: Formula library, database optimization strategies, troubleshooting guide

---

For questions or feature requests, please open an issue on GitHub.

**License**: MIT — See LICENSE file for details.# Changelog

All notable changes to this project will be documented in this file.
