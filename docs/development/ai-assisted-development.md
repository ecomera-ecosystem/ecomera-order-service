# AI-assisted development

`AGENTS.md` is the shared repository guide for Codex and other coding agents. Focused Skills are stored in `.agents/skills/<skill-name>/SKILL.md`; YAML `name` and `description` help Codex match workflows to tasks. Contributors may invoke a Skill explicitly when their Codex interface supports it.

Add Skills only for recurring order-service work, keep them self-contained, and avoid duplicating shared instructions. Validate frontmatter when the Agent Skills validator is available. Keep API, Feign, Kafka event, migration, and test guidance synchronized with code. Do not equate configured integrations with external runtime availability.

State acceptance criteria and integration assumptions in requests. Have Codex inspect affected boundaries before changing them, then review the complete focused diff and actual verification output. Commit, push, merge, and deploy only with explicit authorization.
