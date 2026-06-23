# 🛠 SoleMate AI Workshop — Prompt Guide

A progressive set of prompts for demonstrating AI-assisted development using
**GitHub Copilot CLI** and **GitHub Copilot Coding Agent (Codex)**.

Each phase builds on the previous one and takes roughly 5–15 minutes live.

---

## 📋 Setup (before the workshop)

```bash
# Clone the repo and open the file
git clone https://github.com/YOUR-ORG/ai-workshop.git
cd ai-workshop
# Open index.html in your browser — this is the starting point
```

Make sure the attendees can see `index.html` open in a browser side-by-side with the editor.

---

## Phase 1 — Copilot CLI: Quick In-Editor Wins (~15 min)

> **Goal:** Show how natural-language prompts in the terminal drive targeted code changes.
> Use `gh copilot suggest` or the Copilot panel in VS Code.

---

### 🎨 Prompt 1A — Dark Mode Toggle

> **Talking point:** "AI can add an entire feature — logic, styling, persistence — in one prompt."

```
Add a dark mode toggle button to the navbar, next to the cart icon.
When clicked, it should switch the entire page between a light and a dark colour scheme.
Use CSS custom properties (already defined in :root) to implement the dark theme.
Store the user's preference in localStorage and apply it on page load.
The button should show a 🌙 icon in light mode and a ☀️ icon in dark mode.
All changes must be contained within the existing <style> and <script> tags in index.html.
```

**What to show after:** Toggle it live, reload the page to prove localStorage works.

---

### ⬆️ Prompt 1B — Scroll-to-Top Button

> **Talking point:** "Small UX improvements are trivial with AI — no Stack Overflow needed."

```
Add a circular "Back to Top" button that is fixed in the bottom-right corner of the page
(32px from the right edge, 32px from the bottom).
It should be hidden by default and appear with a smooth fade-in after the user scrolls
down more than 300px.
When clicked, it should smoothly scroll back to the top of the page.
Style it with the existing --color-accent CSS variable and a white ↑ arrow icon.
All changes must stay within the existing <style> and <script> tags.
```

**What to show after:** Scroll down and watch the button appear, click it.

---

### ✨ Prompt 1C — Product Card Hover Effect

> **Talking point:** "Even small polish details are instant — no need to look up CSS transitions."

```
Add a CSS hover animation to each .product-card so that when hovered:
- the card lifts 6px upward (transform: translateY)
- a medium box-shadow appears beneath it
- the transition lasts 0.2 seconds and uses ease-out easing

Do not change any existing styles — only add the new hover rule inside the <style> tag.
```

**What to show after:** Hover over the three product cards.

---

## Phase 2 — Branch + PR Workflow (~10 min)

> **Goal:** Show the full developer workflow: branch → feature → commit → PR — all with AI.

---

### 🌿 Step 1 — Create a Feature Branch

Run this in the terminal with `gh copilot suggest`:

```
Create a new git branch called feature/size-selector, switch to it,
and confirm the active branch name.
```

---

### 👟 Prompt 2A — Size Selector UI

> **Talking point:** "A realistic feature request — the kind that comes from a designer Jira ticket."

```
Add a size selector to each product card in index.html.
Below the product description paragraph, add a row of clickable size buttons
labelled: 38, 39, 40, 41, 42, 43.
Styling rules:
- Small square buttons (36×36px), border-radius: 6px
- Default: white background, --color-border border, --color-text text
- Selected state: --color-accent background, white text, no border
- Only one size can be selected per card at a time
- The row should have a label "Size:" in --color-muted before the buttons

No backend needed — only UI. Keep all changes inside the existing <style> and <script> tags.
```

**What to show after:** Click through different sizes on each card.

---

### 🔖 Step 2 — Commit and Open a Pull Request

```
Stage all changes in index.html, write a conventional commit message
(type: feat, scope: product-card), and open a GitHub pull request with:
- A clear title describing the size selector feature
- A short body summarising what was changed and why
- The label "enhancement"
```

**What to show after:** Open the PR on GitHub and walk through the generated description.

---

## Phase 3 — Copilot Coding Agent / Codex: Issue-Driven Automation (~15 min)

> **Goal:** Show how a well-written GitHub Issue becomes a working PR — without touching the keyboard.

> **Setup:** Create these issues on GitHub **before** the workshop. Then assign them to Copilot
> (or trigger via `@copilot` mention / Codex UI).

---

### 📌 Issue 1 — Sticky Navbar with Scroll Shadow

**Title:**
```
feat: make the navbar sticky and add a scroll shadow
```

**Body:**
```
## What
The navbar should remain fixed at the top of the viewport as the user scrolls down the page.

## Acceptance criteria
- [ ] The navbar uses `position: fixed` (or `sticky`) so it stays visible while scrolling
- [ ] When the page is scrolled more than 10px, add a `box-shadow` beneath the navbar
      to give it visual depth (e.g. `0 2px 12px rgba(0,0,0,0.10)`)
- [ ] The shadow transition should be smooth (0.2s ease)
- [ ] The navbar's height and layout must not change

## Constraints
All changes must be inside the existing `<style>` and `<script>` tags in `index.html`.
Do not add any external libraries or change the HTML structure of the navbar.
```

---

### 📌 Issue 2 — Accessibility Improvements

**Title:**
```
fix: improve accessibility of product cards and interactive elements
```

**Body:**
```
## What
The product section needs several accessibility improvements to meet WCAG 2.1 AA standards.

## Acceptance criteria
- [ ] Each "Add to Cart" button must have an `aria-label` that includes the product name,
      e.g. `aria-label="Add Running Pro X to cart"`
- [ ] All decorative emoji used as images (hero, product images, avatars) must either have
      `aria-hidden="true"` or a meaningful `aria-label` / `role="img"` where appropriate
- [ ] All interactive elements (buttons, links, inputs) must have a clearly visible focus
      ring when focused via keyboard. Use `outline: 2px solid var(--color-accent)` with
      `outline-offset: 2px`. Remove the browser default only after adding this custom one.
- [ ] The newsletter `<form>` must have an accessible name via `aria-label`

## Constraints
Only modify `index.html`. Do not change the visual appearance for mouse/pointer users.
```

---

### 📌 Issue 3 — Skeleton Loading Animation for Product Cards

**Title:**
```
feat: add skeleton loading placeholders for product cards
```

**Body:**
```
## What
Add a "skeleton screen" loading experience for the product cards to make the initial
page load feel faster and more polished.

## Acceptance criteria
- [ ] When the page first loads, each product card should be replaced by a skeleton
      placeholder that mimics the card's layout (image area, title bar, description lines,
      price and button area) using animated grey shimmer blocks
- [ ] The shimmer animation should use a CSS `@keyframes` gradient sweep
      (left-to-right shine effect), not a simple pulse
- [ ] After **1.5 seconds**, the skeleton placeholders must fade out and the real product
      cards must fade in with a smooth opacity transition (0.4s)
- [ ] The layout must not shift (no CLS) — skeleton and real cards occupy the same space

## Constraints
All logic must be self-contained in `index.html` — no external JS or CSS files.
The skeleton should only run once on initial page load (not on subsequent navigations).
```

---

## 💡 Facilitator Tips

| Tip | Details |
|---|---|
| **Show diffs** | After each prompt, open the git diff so attendees see exactly what changed |
| **Break the prompt** | Deliberately give a vague prompt first, show the mediocre output, then refine it — demonstrates prompt engineering |
| **Highlight constraints** | Point out that adding "All changes must stay in the `<style>` tag" avoids AI creating extra files |
| **Live mistake** | If the AI makes a small error, fix it with a follow-up prompt — this is realistic and impressive |
| **Issue quality** | Emphasise that Issue 3 works well *because* it has clear acceptance criteria — garbage in, garbage out |

---

## ⚡ Bonus Prompts (if time allows)

```
Add a "Sale" badge to the Urban Classic product card.
The badge should be a small red pill in the top-right corner of the product image area,
with the text "20% OFF" in white. Style it with position: absolute.
```

```
Add a simple product count badge to the cart button in the navbar.
It should show the number of items added via "Add to Cart" clicks.
Start at 0 (hidden), appear when count > 0. 
Style it as a small red circle with white text, positioned top-right of the cart emoji.
```
