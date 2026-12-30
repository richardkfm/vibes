---
name: web-ux-design
description: Audits and improves the UX and visual design of web pages and web apps, covering hierarchy, spacing, typography, color, states, forms, responsiveness and accessibility. Use when the user invokes /web-ux-design, asks to make a page or app "look better", "more professional", "cleaner" or "less ugly", asks for a design review or UX feedback, shares a screenshot or component and wants it improved, or whenever the agent builds or changes user-facing web UI (landing page, dashboard, form, settings screen), even if nobody says the words "UX" or "design".
---

# Web UX & Design

Most pages that look bad have no visual hierarchy, inconsistent spacing, too many
competing elements and missing states. Fix those before anything else.

## Start with the intent

Name the **one thing** a user should do on this page. It gets the visual weight;
everything else gets quieter. If you cannot tell what it is, that is the first
finding. Raise it before restyling.

Note the audience too. Density that is wrong on a landing page is right in a
trading terminal, so do not turn every UI into the same airy SaaS look.

## The audit

Work in this order, because earlier items constrain later ones.

### 1. Hierarchy
- What stands out first, second and third must match what matters.
- One primary button per view. Secondary actions are outlined or plain;
  destructive ones are set apart.
- One h1, and heading sizes that visibly step down.

### 2. Spacing and alignment
- Use one scale with a 4 or 8px base, and only its steps.
- Space between sections clearly exceeds the space within them.
- Left-align text. Center only short standalone elements.

### 3. Typography
- One typeface is usually enough, two at most.
- Body text of at least 16px, line length 45 to 75 characters (`max-width: 65ch`),
  line height about 1.5, and 1.1 to 1.3 for large headings.
- No justified text.

### 4. Color and contrast
- One accent color for interactive elements, neutrals for the rest, and red,
  yellow and green only for meaning.
- Contrast of at least 4.5:1 for text, 3:1 for large text and UI controls. `#999`
  on white fails.
- Never encode meaning in color alone; add an icon or a label.

### 5. States
- **Empty**: say what goes here and offer the action that creates it.
- **Loading**: give feedback for anything slower than about 200ms, without a
  layout jump when content arrives.
- **Error**: what went wrong in plain words, and what the user can do.
- **Success**: confirm important actions.
- Hover, `:focus-visible`, active and disabled styles on every control. Never
  remove a focus outline without replacing it.

### 6. Forms
- Visible labels above the inputs. A placeholder is not a label.
- Validate on blur or submit, not on every keystroke, and never clear the input.
- Put the error next to its field and say how to fix it.
- Mark optional fields when most are required.
- Use the right `type`, `inputmode` and `autocomplete`. Never block paste.

### 7. Responsiveness
- Check about 375, 768 and 1440px. Look for horizontal scroll, navigation that
  does not collapse, tables without an `overflow-x: auto` container and grids that
  should stack.
- Add a breakpoint where the layout breaks, not where a device ends.

### 8. Accessibility (WCAG 2.2 AA is the baseline)
- `button` for actions, `a` for navigation, real `label`s, landmarks (`nav`,
  `main`).
- The primary flow works by keyboard, in a logical order, and sticky headers do
  not cover the focused element.
- Targets of at least 24 by 24px, and about 44px for touch.
- `alt` text on informative images, `alt=""` on decorative ones.
- Respect `prefers-reduced-motion`.

## Deliver

**Review only**: lead with the two or three changes that matter most, each as
problem, why it hurts, and a concrete fix with values ("section padding varies from
12 to 37px; use 24px throughout"). Leave out categories with nothing important.

**Changing an existing UI**: fix in audit order, using the project's own tokens and
components. If there is no spacing or color system, add a small one as CSS
variables. Render the page at the three widths and look at it. If you cannot, say
that the check was done by reading the CSS.

**Building from scratch**: set the spacing scale, type scale and palette first.
Design the empty, loading and error states together with the normal one.

## Related skills

- `humanize-language`: the words on the page, such as headlines, empty states,
  error messages and button labels.
