<!-- readme-kopf:anfang (erzeugt: dev/readme-kopf.py) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Janeway-Technology/.github/main/assets/wortmarken/janeway-api-docs-dunkel.svg">
    <img alt="Janeway API Docs" src="https://raw.githubusercontent.com/Janeway-Technology/.github/main/assets/wortmarken/janeway-api-docs-hell.svg" width="440">
  </picture>
</p>

<p align="center"><b>Claude-Code-Plugin für Janeway Cloud: Skill und MCP-Server für Drive, Datenbanken, Workflows und Agenten, ohne Schlüssel im Repo</b></p>

<p align="center"><a href="https://github.com/Janeway-Technology">Janeway Technology</a> › <a href="https://github.com/Janeway-Technology/janeway-suite">Janeway Suite</a> › Claude Plugin</p>
<!-- readme-kopf:ende -->

---

## Was es ist

Das Claude-Code-Plugin für Janeway Cloud: ein Skill und der MCP-Server `janeway` (`https://api.janeway.io/mcp`). Damit arbeitet Claude Code mit Drive, Datenbanken, Workflows und Agenten, mit den Rechten der angemeldeten Person. Das Repo enthält keine Schlüssel, die Anmeldung läuft im Browser über das Janeway-Konto.

## Installieren

```bash
claude plugin marketplace add Janeway-Technology/janeway-claude-plugin
claude plugin install janeway@janeway
```

Danach in Claude Code `/mcp` öffnen und bei `janeway` anmelden. Wer nur den MCP-Server will: `claude mcp add --transport http janeway https://api.janeway.io/mcp`.

## Aufbau

- `.claude-plugin/marketplace.json`: der Marketplace `janeway`
- `janeway/.claude-plugin/plugin.json`: Plugin `janeway`
- `janeway/.mcp.json`: HTTP-MCP-Server
- `janeway/skills/janeway/SKILL.md`: der Skill (Arbeitsbereich, API-Schlüssel per Link, Grenzen)

## Weiterführend

Anleitung: [console.janeway.io/anleitungen/claude](https://console.janeway.io/anleitungen/claude). Der Stand hier wird aus der Konsole erzeugt (`janeway-api-docs`, `lib/claude-plugin.ts`); Änderungen gehören dorthin.

---

<p align="center"><sub>Janeway Technology · Neuruppin, Brandenburg</sub></p>
