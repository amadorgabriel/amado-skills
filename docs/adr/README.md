# Architecture Decision Records (ADRs)

Decisões curtas sobre como este repositório organiza, instala e mantém skills entre múltiplos agentes.

| ADR | Decisão | Status |
| --- | --- | --- |
| [001](./001-categorized-skills-layout.md) | Organizar skills em `skills/<categoria>/<nome>/` | Substituída pela 005 |
| [002](./002-multi-agent-install-scripts.md) | Instalar por cópia em `~/.claude/skills` e `~/.cursor/skills` | Aceita |
| [003](./003-agent-agnostic-rules.md) | Centralizar regras do repo em `AGENTS.md` + `CLAUDE.md` | Aceita |
| [004](./004-plugin-external-and-in-progress-buckets.md) | Plugin Claude Code e buckets `external/` e `in-progress/` | Parcialmente substituída pela 005 e pela 006 |
| [005](./005-plugins-marketplace.md) | Marketplace de plugins (`career`, `productivity`; `diary` e `job` em `frozen-plugins/`) | Aceita; eixo `in-progress/` substituído pela 006 |
| [006](./006-plugin-is-the-distribution-unit.md) | O plugin é a unidade de distribuição; rascunhos em `drafts/`, terceiros em `external/` | Aceita |