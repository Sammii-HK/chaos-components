# chaos components

<p align="center">
  <img src="./docs/media/hero.gif" alt="The chaos components page: a button that lunges at the cursor, a tooltip that follows it, shimmering text and a card that tilts" width="100%" />
</p>

<p align="center"><strong>Fun, beautiful and slightly unusable UI experiments: the ones that didn't make it into <a href="https://github.com/Sammii-HK/prism">Prism</a>.</strong></p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue?style=flat-square" alt="MIT licence" /></a>
  <img src="https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript, strict mode" />
  <img src="https://img.shields.io/badge/Tailwind-4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/Vite-7-646cff?style=flat-square&logo=vite&logoColor=white" alt="Vite 7" />
</p>

---

Each component here was built with care: hand-tuned spring physics, colour that follows your cursor (or finger, or keyboard focus), and `prefers-reduced-motion` handling. Then each was charged with a crime against usability and sent away from Prism, which is meant to be usable. This repository is where they live now.

It is a small Vite app, not a published package. You run it to play with the experiments, and you copy the files you like into your own project.

## The gallery

### The accused

Four interactive components, each with a charge sheet. The page also lists them as numbered exhibits.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/media/magnetic-button.gif" alt="A button stretching toward the cursor and glowing as the cursor approaches" width="100%" />
      <br /><strong>Magnetic button</strong> (<a href="./src/crimes/magnetic-button.tsx"><code>magnetic-button.tsx</code></a>)<br />Charge: moving the target. It leans toward the cursor on a spring, so what you are aiming at is never quite where you aimed.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/media/fluid-tooltip.gif" alt="A tooltip reading 'I'll follow you anywhere' trailing the cursor over a Hover me button" width="100%" />
      <br /><strong>Fluid tooltip</strong> (<a href="./src/crimes/fluid-tooltip.tsx"><code>fluid-tooltip.tsx</code></a>)<br />Charge: loitering. It trails the cursor with a lag instead of staying beside the thing it describes. It also opens on keyboard focus and closes on Escape.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/media/shimmer-text.gif" alt="The words 'Look at me' with a faint band of light travelling across them as the cursor moves around the card" width="100%" />
      <br /><strong>Shimmer text</strong> (<a href="./src/crimes/shimmer-text.tsx"><code>shimmer-text.tsx</code></a>)<br />Charge: being a screensaver. A band of light sweeps the words on a loop, whether or not anyone asked. It is subtle on purpose.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/media/tilt-card.gif" alt="A card with a coloured border glow that shifts as the cursor circles it" width="100%" />
      <br /><strong>Tilt card</strong> (<a href="./src/crimes/tilt-card.tsx"><code>tilt-card.tsx</code></a>)<br />Charge: leaning. The card turns toward the cursor, three degrees at most by default, so the border glow does most of the visible work.
    </td>
  </tr>
</table>

### Toys

Four canvas sketches with no job at all.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/media/gravity-wells.gif" alt="Clicking drops attractors that pull particles in from the edges into coloured orbits" width="100%" />
      <br /><strong>Gravity wells</strong> (<a href="./src/toys/gravity-wells.tsx"><code>gravity-wells.tsx</code></a>)<br />Click to drop an attractor. Particles spawn at the edges and fall into orbit. Click near a well to remove it.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/media/fluid-mesh.gif" alt="A grid of connected points bulging away from the cursor like fabric" width="100%" />
      <br /><strong>Fluid mesh</strong> (<a href="./src/toys/fluid-mesh.tsx"><code>fluid-mesh.tsx</code></a>)<br />A grid of springs that deforms around the cursor. Click for a shockwave.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/media/text-dissolve.gif" alt="The word CHAOS scattering into coloured particles as the cursor passes over it, then reassembling" width="100%" />
      <br /><strong>Text dissolve</strong> (<a href="./src/toys/text-dissolve.tsx"><code>text-dissolve.tsx</code></a>)<br />The word CHAOS, sampled into particles. Hover and the letters scatter; move away and they reassemble. Click to explode the lot.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/media/colour-field.gif" alt="Soft overlapping blobs of colour drifting and shifting with the cursor, with small particle bursts on click" width="100%" />
      <br /><strong>Colour field</strong> (<a href="./src/toys/colour-field.tsx"><code>colour-field.tsx</code></a>)<br />Overlapping radial colour blobs that drift and respond to the cursor. Click to spill a burst of particles.
    </td>
  </tr>
</table>

## Run the demo

Requires Node and npm. Developed against Node 23 and npm 10; the repository does not pin a version.

```bash
git clone https://github.com/Sammii-HK/chaos-components.git
cd chaos-components
npm install
npm run dev
```

Vite serves the app at <http://localhost:5173> (it picks the next free port if that one is taken). To type-check and produce a production build:

```bash
npm run build     # tsc --noEmit && vite build, output in dist/
npm run preview   # serve the built dist/ locally
```

There is no test suite, linter or CI configured. `npm run build` (which type-checks in strict mode) is the only automated check.

The page loads Geist and Geist Mono from Google Fonts (see `index.html`), so a first load needs network access to look exactly as shown above. Without it, the page falls back to the system fonts.

## Using a component in your own project

Nothing here is published to npm, so you copy files. Each component is one file plus a few helpers in `src/lib/`.

| You want | Copy |
| --- | --- |
| Magnetic button, Shimmer text, Tilt card | the component from `src/crimes/`, plus `src/lib/gradient.ts`, `src/lib/attention.ts` and `src/lib/reduced-motion.ts` |
| Fluid tooltip | `src/crimes/fluid-tooltip.tsx`, plus `src/lib/gradient.ts` and `src/lib/reduced-motion.ts` |
| Any toy | the toy from `src/toys/`, plus `src/lib/use-pointer.ts`, `src/lib/pointer-context.tsx`, `src/lib/attention.ts`, `src/lib/reduced-motion.ts` and (except Colour field) `src/lib/gradient.ts` |

Your project needs React 19 and Tailwind CSS 4: the components are styled with Tailwind utility classes. Then:

```tsx
import { MagneticButton } from "./crimes/magnetic-button";
import { TiltCard } from "./crimes/tilt-card";
import { ShimmerText } from "./crimes/shimmer-text";
import { FluidTooltip } from "./crimes/fluid-tooltip";

export const Example = () => (
  <>
    <MagneticButton radius={150} strength={50} onClick={() => alert("You got it")}>
      Try to click me
    </MagneticButton>

    <FluidTooltip content="I'll follow you anywhere">
      <button>Hover me</button>
    </FluidTooltip>

    <ShimmerText speed={0.5} className="text-3xl font-light">Look at me</ShimmerText>

    <TiltCard tiltMax={3} className="w-60">
      <div className="p-5">Quarterly report</div>
    </TiltCard>
  </>
);
```

The toys are default exports that fill their positioned parent, so give them a sized, `relative` container:

```tsx
import GravityWells from "./toys/gravity-wells";

<div className="relative aspect-[4/3]">
  <GravityWells />
</div>
```

Wrapping the app in `PointerProvider` (from `src/lib/pointer-context.tsx`) is optional. It lets several toys share one pointer listener; without it each toy binds its own. This example is lifted from how `src/App.tsx` uses the components; I have not published or tested it as a separate package.

### Props

| Component | Prop (default) |
| --- | --- |
| `MagneticButton` | `radius` (200), `strength` (35), `spring` (0.08), `damping` (0.75), `glowIntensity` (0.6); also accepts normal button props |
| `FluidTooltip` | `content`, `offset` (12), `className` |
| `ShimmerText` | `speed` (1, roughly a three second cycle), `className` |
| `TiltCard` | `tiltMax` (3, degrees), `perspective` (800, px), `glowIntensity` (0.4), `className` |

## Accessibility, honestly

The four "crimes" are the careful ones, and they do the following (read from the source, not audited with assistive technology):

- Mouse, touch and keyboard focus all move the point of attention that drives the effects (`src/lib/attention.ts`), so tabbing to a button lights it up the way hovering does.
- They check `prefers-reduced-motion` on every frame (`src/lib/reduced-motion.ts`). With it on, the effects stop following or drifting.
- The tooltip uses `role="tooltip"` and `aria-describedby` on the trigger, and Escape closes it.

The four toys are plain `<canvas>` elements with a click handler. They have no keyboard interaction, no accessible name and no reduced-motion branch of their own, so treat them as decoration. See [Known issues](#known-issues).

## Project structure

```
src/
  App.tsx            the demo page: numbered "crimes" and the toy frames
  main.tsx           React entry point
  index.css          Tailwind import, Geist fonts, dark background
  crimes/            the four components
    magnetic-button.tsx
    fluid-tooltip.tsx
    shimmer-text.tsx
    tilt-card.tsx
  toys/              the four canvas sketches
    gravity-wells.tsx
    fluid-mesh.tsx
    text-dissolve.tsx
    colour-field.tsx
  lib/               shared helpers
    gradient.ts        position-to-colour functions (pastelColour, cursorColour, ...)
    attention.ts       one set of window listeners for mouse, touch and keyboard focus
    pointer-context.tsx / use-pointer.ts   smoothed shared pointer for the toys
    reduced-motion.ts  live prefers-reduced-motion reading
    cursor-glow.tsx    the soft light that trails the cursor on the demo page
docs/media/          the GIFs used in this README
```

On the demo page, each toy mounts only while it is on screen (an `IntersectionObserver` in `App.tsx`), so the four animation loops do not all run at once.

## Relationship to Prism

[Prism](https://github.com/Sammii-HK/prism) is Sammii's library of usable React components. This repository holds experiments that were removed from it: Prism's contributing guide says that components which move the target, chase the cursor or loop forever belong here instead, and the first commit in this repository's history is titled "Exile the unusable components from Prism". The colour and attention helpers in `src/lib/` carry over Prism's cursor-mapped colour idea, which is why the two feel alike.

The code is not shared between the two repositories and this repo has no dependency on Prism. Prism's live site is at <https://prism.sammii.dev>.

## Known issues

Found while writing this README. Nothing was changed in the code.

- The doc comment in `src/toys/gravity-wells.tsx` says "Double-click a well to remove it. Scroll to adjust particle spawn rate." The code removes a well on a single click and has no scroll handler. The on-page hint is correct.
- The four toys have no `prefers-reduced-motion` branch (only the shared pointer clock stops) and no keyboard or screen reader support.
- There are no tests, lint script or CI.

## Contributing

New experiments, fixes and honest bug reports are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Licence

[MIT](./LICENSE), copyright 2026 Sammii Kellow.
