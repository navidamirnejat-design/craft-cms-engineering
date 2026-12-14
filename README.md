# Craft CMS Engineering

Craft CMS done properly: sections, Matrix, Project Config, Twig, plugins, and multi-site.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** کرافت CMS: مدل محتوا، Matrix، پروژه‌کانفیگ، Twig، افزونه و امنیت.

## Why this exists

Craft is a commercial, security-focused CMS with the best editorial UX in the PHP ecosystem. It uses Yii2 under the hood, Twig for templates, and a **Project Config** YAML layer that makes schema changes deployable. It is the right choice for agencies that need custom content modeling, multi-site, and a client-friendly control panel — and can budget for licenses and renewals.

## When to use it

- Building a Craft site, section, entry type, field, or Matrix.
- Twig templates, element queries, eager-loading, image transforms.
- Plugin/module development or GraphQL.
- Multi-site/localization and Persian/RTL.
- Auditing security, Project Config, deployment, or performance.
- Choosing between Craft, Statamic, October, and WordPress.
- Packaging a Craft plugin/theme or a client handoff.

## What it covers

- Non-negotiables
- Editions and licensing
- Core concepts
- Build workflow
- Content modeling
- Security
- Performance
- Multi-site, localization, RTL
- Deployment and operations
- Plugins and modules
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Project Config committed; production `allowAdminChanges=false`.
- [ ] `devMode=false`, `securityKey` backed up, HTTPS, secure cookies.
- [ ] 2FA/passkeys enforced; user groups/permissions reviewed.
- [ ] Eager-loading audited; cache layers configured.
- [ ] Queue worker + scheduler supervised; image transforms pre-generated.
- [ ] GraphQL disabled or scoped; uploads validated/sanitized.
- [ ] Persian/RTL verified with real content; dates/numbers correct.
- [ ] Backups (DB + storage + Project Config) restore-tested.
- [ ] License renewals (Craft + plugins) tracked.
- [ ] Handoff docs: roles, edit flow, deploy/rollback, updates.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/craft-cms-engineering.git ~/.agents/skills/craft-cms-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/craft-cms-engineering.git ~/.claude/skills/craft-cms-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/craft-cms-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک سایت کرافت با مدل محتوای سفارشی بساز
- پروژه‌کانفیگ کرافت را برای استقرار چندمحیطی بررسی کن
- امنیت و پرفورمنس این سایت Craft را آدیت کن

Or name it explicitly: *"Use the `craft-cms-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`statamic-engineering`](https://github.com/navidamirnejat-design/statamic-engineering) — Statamic Engineering
- [`october-cms-engineering`](https://github.com/navidamirnejat-design/october-cms-engineering) — October CMS Engineering
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
