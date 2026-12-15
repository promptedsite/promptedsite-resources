# Rebuilding Framer Templates in React with Cursor

## Extracting Tokens and Hierarchy from Framer Templates

Moving a design from a visual canvas into production code requires breaking down the visual layers into structured specifications before writing any React components. Framer structures sites around visual frames, layout stacks, and spring-based interactions. When translating these into clean code with Cursor, your first step is extracting three core elements from the visual editor: design tokens, layout hierarchy, and animation parameters.

### Design Tokens
Open the Framer template and inspect the right-hand panel. Locate the shared styles section to find the primary color variables, background surface shades, and typography presets. Note the exact hex or oklch color codes, font families, font weights, line heights, and letter spacing values. In Framer, letter spacing is often set as a percentage or small em unit, which maps directly to Tailwind tracking classes such as tracking-tight or tracking-wide.

### Layout Hierarchy
Framer organizes elements into Frames and Stacks. A Framer Stack represents a CSS flexbox container. Check whether the stack direction is set to vertical or horizontal, along with its gap, padding, and alignment distribution. A vertical stack with twenty-four pixels of gap translates directly to a flex column with a gap utility. If a section uses a grid layout, record the number of columns, column min-max widths, and gap measurements. Watch out for layers set to absolute positioning on the canvas; wherever possible, translate these into relative flex or grid containers so your React app remains fully responsive.

### Animation Physics
Framer relies primarily on physical spring simulations rather than standard bezier curves. Select an animated layer or component variant in Framer and open the transition settings. Look for three key numbers: stiffness, damping, and mass. Recording these values allows you to reproduce the exact tactile feel using Framer Motion inside React.

## Setting Up the Codebase

To prepare a lightweight development environment ready for Cursor, initialize a Vite project with React, TypeScript, and modern Tailwind CSS. Using the dedicated Vite plugin eliminates legacy configuration steps and integrates smoothly with modern tooling.

Run the following commands in your terminal:

```bash
npm create vite@latest framer-rebuild -- --template react-ts
cd framer-rebuild
npm install framer-motion lucide-react clsx tailwind-merge
npm install -D tailwindcss @tailwindcss/vite
```

Next, configure your Vite configuration file to load the Tailwind plugin:

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

Replace the contents of your main CSS entry file with the Tailwind import directive:

```css
@import "tailwindcss";
```

This setup provides a lean runtime environment that supports utility styling, icon rendering, and declarative motion components.

## Constructing Targeted Cursor Prompts

Cursor delivers the best results when you supply the extracted design tokens, component structure, and physics parameters in a structured markdown prompt. Rather than asking the editor to make an arbitrary landing page, feed it the exact blueprint of the template section you inspected.

If you prefer pre-built foundations built specifically for AI-assisted editors, exploring [motion templates](https://promptedsite.com/guides/motion-templates) from PromptedSite provides markdown prompts engineered to reproduce animations alongside clean React source files.

Here is an example prompt structure to use inside Cursor Composer when recreating a hero section from a Framer template:

```markdown
Create a React hero component matching the following Framer template specifications.

Styling and Palette:
- Background: Dark background using neutral-950 with a subtle radial gradient overlay.
- Typography: Large heading with tracking-tight and font-semibold. Muted body text using neutral-400.
- Accent Badge: Rounded pill border with neutral-800 and subtle text styling.

Layout Structure:
- Container: Max width of four-xl centered horizontally with padding on small screens.
- Stack: Vertical column layout with center alignment and progressive spacing.

Animation Specifications:
- Library: framer-motion
- Transition type: Spring physics with stiffness 260 and damping 20.
- Sequence: Initial load staggered entrance. The badge appears first, followed by the main heading, and then the paragraph description.
- Initial state: opacity 0, y offset 20 pixels.
- Target state: opacity 1, y offset 0 pixels.

Component Requirements:
- Written in TypeScript with strict prop typings.
- Use utility classes matching modern Tailwind standards.
```

## Implementing Spring Physics and Gestures

Once Cursor generates the initial component structure, verify that the motion parameters match the Framer prototype. In Framer templates, hover interactions often include a subtle lift and lighting shift. In React, you implement these using motion props such as whileHover and whileTap.

Here is a complete, typed implementation of a card component featuring extracted spring values, entrance transitions, and hover states:

```tsx
import React from "react";
import { motion, type Transition } from "framer-motion";
import { ArrowUpRight } from "lucide-react";

interface FeatureCardProps {
  title: string;
  description: string;
  tag: string;
  delay?: number;
}

const framerSpring: Transition = {
  type: "spring",
  stiffness: 260,
  damping: 20,
};

export const FeatureCard: React.FC<FeatureCardProps> = ({
  title,
  description,
  tag,
  delay = 0,
}) => {
  return (
    <motion.article
      initial={{ opacity: 0, y: 24 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ ...framerSpring, delay }}
      whileHover={{
        y: -4,
        transition: { type: "spring", stiffness: 350, damping: 25 },
      }}
      className="group relative rounded-2xl border border-neutral-800 bg-neutral-900/40 p-6 backdrop-blur-sm transition-colors hover:border-neutral-700"
    >
      <div className="flex items-center justify-between">
        <span className="rounded-md border border-neutral-800 bg-neutral-900 px-2.5 py-1 text-xs text-neutral-400">
          {tag}
        </span>
        <ArrowUpRight className="h-4 w-4 text-neutral-500 transition-colors group-hover:text-neutral-200" />
      </div>
      <h3 className="mt-4 text-lg font-medium tracking-tight text-neutral-100">
        {title}
      </h3>
      <p className="mt-2 text-sm leading-relaxed text-neutral-400">
        {description}
      </p>
    </motion.article>
  );
};
```

## Reviewing and Refining the Generated Code

After Cursor finishes writing the component tree, run through a short checklist to ensure production stability:

1. Replace fixed pixel widths. Framer templates frequently place elements inside fixed-pixel wrappers. Ensure Cursor converts these into responsive max-width containers combined with auto margins.
2. Maintain consistent spring constants. Keep your spring configuration values in a shared constants file so your entire application shares the same fluid motion characteristics.
3. Verify server boundaries. If you plan to migrate the generated code into Next.js or another server-rendered framework, place the client directive at the top of any file that imports Framer Motion hooks or motion components.
4. Clean up redundant wrappers. Visual builders often generate nested wrapper divs to handle visual constraints. Ask Cursor to flatten unnecessary parent elements into single flex or grid containers to keep the DOM tree clean.

---

*Disclosure: published by the official PromptedSite account (promptedsite.com); drafted with AI assistance.*
