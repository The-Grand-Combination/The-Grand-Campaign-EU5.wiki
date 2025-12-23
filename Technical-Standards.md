# Technical Standards

> [!IMPORTANT]
> **This page is a Work in Progress! If you could help us add more information, please do so by submitting a PR.**

To maintain a high-autonomy environment without evolving into chaos, a set of standards and rules for workflow and contributions is required. This page outlines how to write code that gets merged and how to work with the repository without breaking a branch.

## Tools & Setup

The team recommends the use of the following tools to speed up modding processes.

* Editor: Visual Studio Code
  * Extensions: CWTools for syntax highlighting and error checking.
* Git Client: GitHub Desktop or VSCode's integrated Git.
* Image Editor: Paint.Net for visual elements. GIMP for map.

## Work Lane System

Tasks are categorized into lanes to determine the level of scrutiny and autonomy required to perform a task.

<table>
<thead>
<tr>
<th>Lane</th>
<th>Scope</th>
<th>Autonomy</th>
<th>Process</th>
</tr>
</thead>
<tbody>
<tr>
<td>🟢Express</td>
<td>
Isolated flavor content/mechanics, map fixes, typos, localization, visual tweaks
</td>
<td>High</td>
<td>
* No prior approval needed.
* Self assign and start working.
* Simple PR review.
</td>
</tr>
<tr>
<td>🟡Structured</td>
<td>
Complex event chains, minor mechanic rework, major balance tweaks.
</td>
<td>Medium</td>
<td>
* Coordination with coordinators.
* Team approval needed for merge.
* Standard PR review.
</td>
</tr>
<tr>
<td>🔴Supervised</td>
<td>
Core mechanics, major restructuring.
</td>
<td>Low</td>
<td>
* Requires structured planning.
* Community polling and team oversight needed.
* Strict PR review.
</td>
</tr>
</tbody>
</table>

## GitHub Workflow

The project is managed using GitHub, and as such, there needs to be a set of rules and standards when working with the repository.

### Branching

`main`: Main and live version. Always stable, always playable.
`dev`: Integration and testing version. Features are merged first for testing. Updates frequently.
`feat/*`: Feature workplace version.

#### Naming Conventions

The repository enforces strict naming rules. You must use these prefixes or the system will reject your branch.

`feat/something-new`: For new features and content.
`bugfix/something-issue-name`: For bug fixes.
`hotfix/quick-fix`: For emergency fixes.
`epic/large-feature-work`: For large-scale, long-term work.

### Commit Standards

One task = one commit. Do not bundle map fixes with an economy rework.\
Follow this naming convention to automate patch notes.

* Feat: New mechanics/content.
* Fix: Bug or logic fixes.
* Refactor: Code changes without behavior changes.
* Style: Code formatting and localization.
* Docs: Documentation updates.
* Chore: Internal GitHub tasks.

## Coordination Protocol

Most systems are interconnected, and because of this, an impact assessment on new features is needed if your work touches domains outside the main scope.

### Rule

If you are, for example, working on politics, but need to make changes to good values (economy), you must consult the economy coordinator or a developer.

### Guardrails Protocol

Coordinators may request a temporary freeze to new features or specific files if they are undergoing heavy rework; this is to prevent major merge conflicts and systems from breaking, causing bottlenecks.

## Scripting Standards

Code must be readable by anyone reading it. If only you can understand it, you need to explain it.

### Formatting and Syntax

* Indentation: Four spaces, use tabs.
* Encoding: UTF-8 with BOM.
* Headers: Use clear, distinct headers for script blocks.

### Variable Naming

* Snake case only: `lowercase_with_underscores`.
* Descriptive: Names must express purpose, not just context
  * Good: `pop_income_after_taxes`, `tariff_price_multiplier`
  * Bad: `income`, `OutMulti`, `val1`

### Logic Rules

* No magic numbers: Do not use unexplained, raw literals (numbers) in formulas. Define them first.
  * Good: `factor = liberal_consciousness_modifier`
  * Bad: `factor = 1.5`
* Avoid deep nesting, break complex logic into modules.
* Do not use global scopes or daily updates unless absolutely necessary. Justify high-cost loops with comments.

### Commenting Standards

* Explain what the script does, on a general level.
  * `# Liberal consciousness from met needs`
* Explain math and other non-evident variables.
  * `# consciousness_multiplier = base_value * current_value`
* Write header comments for large, related script blocks.
  * `# These scripts calculate Pop consciousness based on ideology`

## Localization Standards

Localization needs to be era and context aware. Unless part of an Easter Egg or contextually appropriate, localization must:

* Be mildly formal, concise, and era-relevant.
* Not contain modern slang (vibes, based, etc.)
* Be sorted alphanumerically within files.

### Examples

#### Good

"Turmoil in Vienna. Academics have erected barricades... [name] has fled the city."

#### Bad

"The vibes are off in Vienna. Metternich ran away in 1848!"



## Pull Request Standards

We encourage submitting draft PRs for unfinished work to get early feedback.

### Definition of Done

A feature is only considered to be complete if:

* Logic works as intended.
* Localization is present.
* Visuals use at least placeholder assets.
* No debug code is present.

### Documentation

Every Pull Request requires a short summary; you don't need a wall of text, but you must answer:

* What was changed?
* Why does it matter?
* Does it break save games?