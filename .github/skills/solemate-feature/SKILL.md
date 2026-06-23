---
name: solemate-feature
description: "Add a new UI feature or enhancement to the SoleMate workshop page (index.html). Use when: adding interactivity, animations, new sections, or UI polish to the workshop demo; generating a well-constrained prompt for Copilot; ensuring changes stay inside the existing style/script tags and use the CSS design tokens already defined in :root."
argument-hint: 'Describe the feature you want to add, e.g. "product image zoom on hover"'
---

# SoleMate Feature Skill

Helps you add features to the single-file SoleMate workshop demo while respecting
the project's constraints and design system.

## Constraints (apply to every change)

1. All CSS must stay inside the existing `<style>` tag.
2. All JavaScript must stay inside the existing `<script>` tag.
3. No external libraries, CDN links, or additional files.
4. Use the CSS custom properties already defined in `:root`:
   - `--color-bg`, `--color-surface`, `--color-border`
   - `--color-text`, `--color-muted`
   - `--color-accent` (#d45f2e), `--color-accent-dk` (#b84e23)
   - `--color-white`
   - `--radius` (12px), `--shadow-sm`, `--shadow-md`
   - `--font-sans`, `--transition` (0.2s ease)
5. Do **not** change existing styles — only add new rules.
6. Prefer progressive enhancement: the page must still work without JS.

## Procedure

1. **Clarify** the feature if the description is vague — ask for the exact
   element(s) affected and the desired interaction.
2. **Derive a branch name** from the feature description using the pattern
   `feature/<short-kebab-slug>`, e.g. `feature/image-zoom`.
3. **Create a git worktree** for isolated development:
   ```bash
   git worktree add ../ai-workshop-<short-slug> -b feature/<short-slug>
   ```
   All edits happen in that worktree directory, never in the main checkout.
4. **Plan** which HTML element(s) need changes and whether the feature requires
   new HTML, CSS only, or CSS + JS.
5. **Draft the implementation** inside the relevant `<style>` / `<script>` blocks
   of the worktree's `index.html`.
6. **Self-check** against the constraints above before finalising.
7. **Suggest a demo step** — one sentence the presenter can say while showing
   the feature live.
8. **Ask the user** whether they want to apply the feature:

   > "The feature looks good. Do you want me to commit and push it and open a PR?"
   - **If yes** → proceed with [Apply & PR](#apply--pr-workflow).
   - **If no** → leave the worktree in place so the user can review manually.

## Apply & PR Workflow

Run these steps inside the worktree directory (`../ai-workshop-<short-slug>/`):

```bash
# 1. Stage and commit
git add index.html
git commit -m "feat(<short-slug>): <one-line description>"

# 2. Push the branch
git push -u origin feature/<short-slug>

# 3. Open a Pull Request (GitHub CLI)
gh pr create \
  --title "feat: <short-slug description>" \
  --body "$(cat <<'EOF'
## What
<One-paragraph summary of the feature>

## Acceptance criteria
- [ ] <criterion 1>
- [ ] <criterion 2>

## Constraints
All changes are contained within the existing `<style>` and `<script>` tags in `index.html`.
EOF
)" \
  --base main \
  --label enhancement
```

After the PR is open, share the URL with the user.

## CSS Design Reference

```
Background layers : --color-bg (page) → --color-surface (cards/sections)
Borders           : --color-border
Typography        : --color-text (body) / --color-muted (captions, labels)
Brand / CTA       : --color-accent, hover → --color-accent-dk
Elevation         : --shadow-sm (subtle) / --shadow-md (hover / modal)
Shape             : --radius on cards; 50px on .btn (pill)
Motion            : --transition = 0.2s ease
```

## Example Features Already in the Workshop

| Phase     | Feature              | Technique                                                            |
| --------- | -------------------- | -------------------------------------------------------------------- |
| 1A        | Dark mode toggle     | CSS custom-property override on `[data-theme="dark"]` + localStorage |
| 1B        | Scroll-to-top button | `position:fixed`, `IntersectionObserver` / scroll event              |
| 1C        | Card hover lift      | `transform: translateY` + `box-shadow` transition                    |
| 2A        | Size selector        | Dynamic button group, single-select with JS class toggle             |
| 3 (issue) | Sticky navbar shadow | `position:sticky`, scroll event adds/removes class                   |

Use these as style references when implementing something similar.

## Prompt Template

When generating a Copilot prompt for a new feature, use this structure:

```
<What to build — one sentence>

<Element(s) to target, e.g. ".product-card", "#hero", ".navbar">

Styling rules:
- Use <CSS property> with <value or CSS variable>
- ...

Behaviour:
- <Trigger / event>
- <Expected outcome>

Constraints:
- All changes must stay inside the existing <style> and <script> tags in index.html.
- Do not add external libraries or change the HTML structure outside what is needed.
- Use the existing CSS custom properties (--color-accent, --radius, etc.).
```
