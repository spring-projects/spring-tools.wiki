## Logical Structure View

The Logical Structure view shows the components of a Spring Boot project grouped by their logical role (stereotypes such as controllers, services or repositories) instead of by files and folders. It also shows request mappings and other Spring elements, and it can show what changed since a baseline.

[[/images/vscode-logical-structure.png|Logical Structure view]]

### Opening the view

- **VS Code, Cursor, Theia:** the **Logical Structure** section of the Explorer.
- **Eclipse:** ([[/images/new.svg]] updated to the same features as VS Code) **Window > Show View > Spring > Logical Structure**.

Selecting a node opens the corresponding source code. For [Spring Modulith](Spring-Modulith-Support) projects the application modules form the top level of the tree.

### Tree layout

- Types are grouped by stereotype below the root package(s) of the project. A single root package gets no node of its own; if there are several, each gets one.
- **Select Groups to Show/Hide** chooses which stereotype groups are displayed.
- [[/images/new.svg]] Projects that are not Spring projects are hidden by default (`boot-java.structure.show-non-spring-projects`).
- [[/images/new.svg]] `boot-java.structure.package-nodes` switches off the package nodes (not applied to Modulith projects).

### Including dependencies [[/images/new.svg]]

**Select Dependencies to Include** adds the elements of selected dependencies to a project's tree: workspace projects and JAR dependencies (identified by group and artifact id). Their elements appear as if they were part of the project, and the view shows how many dependencies are included.

Including dependencies and showing changes are mutually exclusive; turning one on turns the other off.

### Tracking changes [[/images/new.svg]]

The view can compare the current structure with a baseline, typically the state of your last git commit.

1. Turn on **Highlight Changes** (or **Hide Unchanged Nodes** to only show the path to changed elements). The first time, you are asked whether baselines should be captured automatically on every git commit (`boot-java.structure.git-baseline-enabled`).
2. Added, removed and modified elements are highlighted. A renamed element appears as one removed and one added element.
3. **Show Changes** opens the diff of the file behind a changed node.

Baselines can also be managed by hand: **Capture Logical Structure Baseline**, **Clear Logical Structure Baseline** and **Select Baseline to Compare Against** (pick an older commit from the retained history; `boot-java.structure.baseline-history-size`, default 10). Baselines are stored in `~/.sts4/.structureBaselines`.

The project row shows which baseline the tree is compared against.

[[/images/vscode-logical-structure-changes.png|Highlighted changes in the Logical Structure view]]

### For AI agents

The same structure and baseline diff are available to AI assistants, see [AI Agent Support](AI-Agent-Support).
