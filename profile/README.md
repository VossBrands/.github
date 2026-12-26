# Voss Brands

**Voss Labs builds small, useful open-source tools for developers.**

Our public projects are designed to work together without becoming mandatory
dependencies. Start with a practical scaffold, review it with reusable agent
instructions, inspect its static website signals, and check local Git history before you ship.

## Public projects

| Project | What it does | Start here |
| --- | --- | --- |
| [Voss Agent Skills](https://github.com/VossBrands/agent-skills) | A catalog of reusable instructions for code review, testing, security, search readiness, and documentation. | [v0.1.0 prerelease](https://github.com/VossBrands/agent-skills/releases/tag/v0.1.0) |
| [Voss Site Audit](https://github.com/VossBrands/site-audit) | A dependency-free Node.js CLI for evidence-based static website audits, with Markdown and JSON reports. | [v0.1.0 prerelease](https://github.com/VossBrands/site-audit/releases/tag/v0.1.0) |
| [Voss Launch Kit](https://github.com/VossBrands/launch-kit) | A dependency-free Node.js scaffold for a static product landing page, with local preview and explicit search-discovery gates. | [v0.1.0 prerelease](https://github.com/VossBrands/launch-kit/releases/tag/v0.1.0) |
| [Voss CLI](https://github.com/VossBrands/cli) | A local, dependency-free command-line companion connecting the three tools; explicit trust for running local code. | [v0.1.0 prerelease](https://github.com/VossBrands/cli/releases/tag/v0.1.0) |
| [Voss Release Guard](https://github.com/VossBrands/release-guard) | A local Git pre-publication scanner for suspected credential and privacy indicators in accessible refs and the staged index. | [v0.1.0 prerelease](https://github.com/VossBrands/release-guard/releases/tag/v0.1.0) |
| [Voss Decision Studio](https://github.com/VossBrands/voss-decision-studio) | A local-first technical decision workbench for transparent weighted comparisons, sensitivity analysis, and regression checks. | [Live demo](https://vossbrands.github.io/voss-decision-studio/) · [v0.2.0 prerelease](https://github.com/VossBrands/voss-decision-studio/releases/tag/v0.2.0) |

## A suggested development workflow

1. **Build:** use Launch Kit to generate a local scaffold with example data.
2. **Review:** use Agent Skills with a compatible, authorized agent environment
   to guide implementation, regression tests, and independent review.
3. **Audit:** give Site Audit a local HTML file to inspect static search,
   accessibility, security-reference, and content signals. HTTP response headers
   remain unverified in local-file mode.
4. **Ship deliberately:** run Release Guard separately against a reviewed
   local Git checkout. Keep its report private, review suspected indicators
   and limitations, replace sample
   content, and validate the deployment separately.

Each tool remains independently usable. For a single local entry point, see the [Voss CLI quick start](https://github.com/VossBrands/cli#commands). The CLI can initialize a reviewed Launch Kit checkout, run its checks, request a local Site Audit report, and validate an Agent Skills catalog. Release Guard is a separate tool, not yet integrated into Voss CLI. The CLI does not auto-install dependencies or deploy projects. Execution requires explicit trust in reviewed local code; it is not a sandbox.

Each repository provides its own README, examples, license, and contribution guidance.

## Project philosophy

- Small, focused tools with documented boundaries.
- Reproducible local examples and meaningful tests.
- Privacy-conscious defaults and explicit publication decisions.
- Honest distinctions between observed results and unverified outcomes.

## Status, contributions, and security

The public catalog is early-stage. Its **prereleases are experimental**;
review each project's documented scope before using it. Static checks and local
tests do not certify production security, accessibility, search rankings, or AI
citations.

Contributions and constructive feedback are welcome through the relevant
repository. For sensitive vulnerability reports, follow that repository's
`SECURITY.md` and use its documented private reporting route. Never post
credentials, private data, real audit reports, or exploitation details in a
public issue.
