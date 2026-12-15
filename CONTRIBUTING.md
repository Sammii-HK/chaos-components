# Contributing to chaos components

Thanks for helping. This repository is where deliberately unusable UI experiments live, so the bar is a little different from a normal component library: the idea is that something is beautiful and well built, and also a bad idea.

Bug reports, fixes, accessibility findings and new experiments are all welcome. For anything large, open an issue first so we can agree the shape.

## Setup

The repository does not pin a Node version; it has been run with Node 23 and npm 10.

```bash
git clone https://github.com/Sammii-HK/chaos-components.git
cd chaos-components
npm install
npm run dev      # http://localhost:5173
```

Before opening a pull request, run:

```bash
npm run build    # type-checks in strict mode, then builds with Vite
```

There is no test suite, linter or CI yet. If you add one, say so in your pull request.

## What belongs here

Experiments that move the target, chase the cursor, loop forever or otherwise get in the user's way. Components that are simply good and usable belong in [Prism](https://github.com/Sammii-HK/prism), whose contributing guide points the playful ones back here.

A good experiment:

- has a clear, one-line "charge": the specific crime against usability it commits
- is built with real care: springs or `requestAnimationFrame` rather than an animation library, and colour mapped to the pointer where it makes sense
- is a single file with a named export (crimes) or a default export (toys), plus a short doc comment with an example
- respects `prefers-reduced-motion` (use `reducedMotionNow()` or `motionTime()` from `src/lib/reduced-motion.ts`)
- works with touch and keyboard focus where it can (subscribe to `src/lib/attention.ts` rather than listening for the mouse directly)
- describes its limits honestly

Being unusable on purpose is the point. Being inaccessible by accident is not, so please do not use the charge as an excuse for missing keyboard or reduced-motion support.

## Adding an experiment

1. Put the component in `src/crimes/<slug>.tsx` (an interactive component) or `src/toys/<slug>.tsx` (a canvas sketch).
2. Reuse the helpers in `src/lib/` instead of adding new ones where you can.
3. Add it to the `crimes` or `toys` array in `src/App.tsx`, with a name, a charge and a line of evidence (crimes) or a hint (toys).
4. Run `npm run dev` and use it yourself. Try it with the keyboard, and with reduced motion switched on in your operating system.
5. Optionally record a short GIF into `docs/media/` (keep it under about 5 MB) and add it to the gallery in the README.

## Writing style

Documentation and comments use UK English (colour, behaviour, licence) and avoid em dashes. Claims in the README should be checked against the code: no invented numbers.

## Licence

By contributing you agree that your contribution is released under the [MIT licence](./LICENSE) that covers this repository.
