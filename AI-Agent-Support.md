## AI Agent Support

Spring Tools gives AI assistants and coding agents access to what it knows about your project: diagnostics, beans, request mappings, logical structure and Spring version information. There are two ways to use it.

| | Embedded MCP server | Agent plugin |
|---|---|---|
| For | AI assistants in your editor (e.g. GitHub Copilot in VS Code or Eclipse, Cursor) | Command-line agents: Claude Code, GitHub Copilot CLI, Codex, OpenCode |
| Runs | inside the Spring Tools language server of your editor | a standalone language server started by the plugin, independent of the editor |
| Status | experimental, off by default | experimental |

### What agents can do

- **Diagnostics:** Spring-specific warnings and quick fix explanations, version validation results, and checks of `application.properties` / `application.yml` / `spring.factories`
- **Project insight:** beans, components and request mappings, logical structure (including Modulith modules), resolved classpath, Java and Spring Boot version, support windows and upcoming releases of Spring projects

### Embedded MCP server (VS Code and Eclipse)

The language server can expose an MCP server (streamable HTTP, path `/mcp`) that AI assistants in your editor can connect to.

- **VS Code, Cursor, Theia:** set `boot-java.ai.mcp-server-enabled` to `true` (default port 50627, `boot-java.ai.mcp-server-port`) and restart the language server. Add `http://localhost:50627/mcp` as an MCP server in your AI assistant.
- **Eclipse:** enable the embedded MCP server under **Preferences > Spring > AI**. The server is then registered automatically with GitHub Copilot for Eclipse.

### Agent plugin [[/images/new.svg]]

The plugin bundles MCP tools, skills, hooks and a reviewer subagent. It uses a standalone language server that works without the Java language server of an editor and finds your Maven and Gradle projects itself.

[[/images/new.svg]] The plugin is now cross-host: besides Claude Code it runs on GitHub Copilot and OpenCode. It reports configuration file diagnostics (properties and YAML), watches standalone projects, handles multi-module Maven workspaces and ships explanation playbooks for all diagnostic codes.

Requirements: Java 21+, Node.js 22+, and a Maven or Gradle project.

**Claude Code**

```
claude plugin marketplace add https://cdn.spring.io/spring-tools/release/claude-plugins/marketplace.json
claude plugin install spring-tools@spring-tools-marketplace
```

Start Claude Code interactively in your project and ask, for example, "Check the project diagnostics for CoffeeController.java". The project shows up once the language server has resolved the build model, which can take a few seconds to a couple of minutes on a cold dependency cache.

**Other agents:** installation for GitHub Copilot CLI, Codex and OpenCode is described in the [plugin README](https://github.com/spring-projects/spring-tools/blob/main/agent-plugins/spring-tools/README.md), which also lists configuration options (JDK, memory, proxy, timeouts).

**Skills** (in Claude Code namespaced as `/spring-tools:<name>`):

| Skill | Purpose |
|---|---|
| `validate` | collect diagnostics for a project and drive the fixes |
| `quickfix` | look up the explanation for a diagnostic code and apply the fix |
| `create-spring-boot-project` | scaffold a project from start.spring.io |
| `beans`, `endpoints` | bean definitions and injection points; request mappings |
| `architecture` | logical structure, baselines and structural changes |
| `spring-versions` | Boot version in use vs. latest releases and support windows |
| `project-info` | project list, Java and Boot version, classpath |
| `refresh` | force a re-index of the workspace |

The `spring-reviewer` subagent reviews the current changes read-only, combining diagnostics with bean, endpoint and structure insight.

The language server watches the workspace and re-indexes changed files on its own, so edits by the agent, a generator or a shell command are picked up automatically.

### AI-assisted explanations (VS Code)

With `boot-java.highlight-copilot-codelens.on` enabled, code lenses offer to explain SpEL expressions, Spring Data queries and AOP annotations using your AI assistant.
