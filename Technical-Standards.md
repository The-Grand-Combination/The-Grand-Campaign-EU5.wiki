# Technical Standards

> [!IMPORTANT]
> **This page is a Work in Progress! If you could help us add more information, please do so by submitting a PR.**

Maintaining a high-autonomy environment without evolving into chaos, a set of standards and rules for workflow and contributions is required. This page outlines how to write code that gets merged and how to work with the repository without breaking a branch.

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
Isolated content, map fixes, typos, localization, visual tweaks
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

## Scripting Standards

Code must be readable by anyone taking a look at it. If only you can understand it, you need to explain it.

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
