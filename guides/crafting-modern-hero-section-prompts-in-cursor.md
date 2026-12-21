# Crafting Modern Hero Section Prompts in Cursor

## Structuring a Hero Section Prompt for AI Code Editors

When asking Cursor Composer or Cursor Chat to generate a landing page hero section, generic prompts like create a modern hero section often lead to generic layouts with missing responsiveness, bad contrast, and boilerplate button styles. To produce production-grade React or HTML code, your prompt should supply precise technical boundaries.

A reliable hero prompt needs four core layers:
1. Visual hierarchy and typography scale: Specify font size pairings, badge positioning, and headline emphasis.
2. Component breakdown: Define the exact elements such as an announcement chip, main headline, secondary paragraph, call-to-action cluster, social proof strip, and visual preview container.
3. Responsive behavior: Explicitly dictate how the content reflows across mobile, tablet, and desktop viewports.
4. Design tokens and styling: State whether you are using Tailwind CSS, CSS modules, or inline utility classes, along with preferred color tokens and spacing units.

Providing these instructions at once saves iterations and prevents the model from guessing your layout requirements.

## Example Prompts for Cursor Composer

Below is an example prompt engineered for Cursor Composer. You can paste this directly into the composer window while working within a React and Tailwind CSS repository.

```markdown
Build a responsive Hero component using React, TypeScript, and Tailwind CSS.

Requirements:
- Layout: Centered column layout with a subtle radial gradient background in dark mode.
- Announcement Pill: At the top, include a pill badge with an active status dot, text indicating a new feature, and a subtle border with backdrop blur.
- Headline: An h1 element with dynamic gradient text on the primary value proposition. Use tracking-tight and maximum width of max-w-4xl.
- Subtitle: A paragraph tag beneath the heading with muted slate color, max-w-2xl, and comfortable line height.
- Actions: Two buttons side by side. The primary button has a subtle border highlight and shadow; the secondary button is an outline ghost button with an arrow icon.
- Social Proof: Below the buttons, add a row showing user avatar circles overlapping slightly, paired with star rating icons and text reading "Trusted by modern engineering teams".
- Interactive Preview: Beneath the text content, place a mock dashboard interface card with simulated code editor tabs and a soft outer glow.
- Accessibility: Semantic section, header, and nav tags where appropriate, with focus-visible rings on interactive buttons.
```

If you prefer a two-column split layout with interactive elements rather than a centered stack, use a prompt structured like this:

```markdown
Create a two-column Hero section in Tailwind CSS for a developer tooling product.

Left Column:
- Tagline pill with rounded-full border.
- Bold headline explaining automated refactoring.
- Two-sentence description focused on developer productivity.
- Email capture form input paired directly with an inline submit button.
- Small microcopy underneath confirming zero spam.

Right Column:
- A simulated terminal window component.
- macOS-style top bar with three colored window control dots.
- Monospace font displaying an automated shell command execution with highlighted syntax tokens.
- Subtle box-shadow and dark slate container styling.

Responsive rules:
- On screens smaller than desktop breakpoint (lg), stack the left column above the right column with appropriate spacing.
```

Curated prompt libraries such as [PromptedSite](https://promptedsite.com/guides/landing-page-prompt) provide full markdown prompts engineered to reproduce animations and layout structures alongside downloadable clean React source code.

## Refining and Polishing Generated Hero Code

Once Cursor generates the initial code, you can use Cursor's inline edit feature or targeted follow-up prompts to refine specific interactions. Avoid asking the model to rewrite the entire component if only one sub-element needs work.

For micro-interactions, target the primary button or interactive preview card directly:

```markdown
Update the primary CTA button in Hero.tsx to include a subtle hover lift transition (translate-y-0.5), an active scale down state, and an ambient glow effect that intensifies on mouse hover.
```

For responsiveness and accessibility audits, prompt Cursor to verify touch targets and contrast:

```markdown
Review the Hero component for viewport edge cases: ensure padding-x prevents text from touching screen edges on narrow devices, and ensure all text elements meet WCAG AA contrast standards against the gradient background.
```

Breaking down the hero section into structural specifications, clear UI component lists, and isolated follow-up prompts allows you to move quickly from a raw idea to a ready-to-deploy hero component in Cursor.

---

*Disclosure: published by the official PromptedSite account (promptedsite.com); drafted with AI assistance.*
