# Salesforce Skills

Reusable, agent-agnostic guidance for designing, implementing, and reviewing Salesforce solutions. Each skill has a short `SKILL.md` entry point and focused references that an agent reads only when relevant to the task.

This repository is a skills collection. The Salesforce DX files provide a workspace for Salesforce source and tooling; they are not the main deliverable.

## Skills

| Skill | Use it for |
|---|---|
| [Salesforce Architect](.agents/skills/salesforce-architect/SKILL.md) | End-to-end Salesforce work across data models, Flow, Apex, LWC, Aura, security, configuration, integrations, and native reports and dashboards. |
| [Salesforce Apex Architect](.github/skills/sf-architect/SKILL.md) | Focused Apex architecture, project structure, code organization, and unit tests. |

Start with the skill that matches the request, then follow its links to the relevant files in `references/`. The broad skill is the starting point for cross-platform work; the Apex-focused skill is useful when the task is specifically about Apex design or code.

## Repository layout

```text
.agents/skills/salesforce-architect/  Broad Salesforce architecture skill
.github/skills/sf-architect/        Apex-focused skill
force-app/                          Salesforce DX source workspace
config/                             Scratch-org configuration
scripts/                            Salesforce CLI examples
sfdx-project.json                   Salesforce DX project configuration
```

The skill files are Markdown and can be read directly by any agent or contributor. No Salesforce org or CLI installation is needed to inspect them. Implementing or validating Salesforce metadata may require the appropriate org, permissions, and tooling for the task.

## Maintaining the skills

- Keep each `SKILL.md` concise: state when to use the skill, its shared principles, and which references to load.
- Put detailed, topic-specific guidance in `references/` and link it from the entry point.
- Keep instructions adaptable to project conventions and independent of a particular agent product.
- Check current official Salesforce documentation, the target org, and API version before recommending release-sensitive features. Use generally available features only.
- Verify local reference links and examples when changing a skill.
