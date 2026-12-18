# Make the copy the user's own

A component copied from Motion Builder lives in the user's project and belongs to them. Change it in this order, and stop at the first tier that does the job.

## Tier 1: props and tokens

Copy, sizes, colours, speed and on/off switches are props. Brand colours go in as props, or through the tokens `make_palette` or `make_brand` write.

Incorrect: editing the file to change a colour the item already takes as a prop.

```tsx
// edited MeshGradient.tsx: const COLORS = ['#0f766e', '#f59e0b']
<MeshGradient />
```

Correct: the prop `get_component` named.

```tsx
<MeshGradient colors={['var(--color-brand-600)', 'var(--color-accent-400)']} />
```

Pass the size a row needs: a demo-sized icon (`size={32}`) is too big in a dense list (`size={20}`).

## Tier 2: free edits to the copy

When props are not enough, change the copied `.tsx` in the user's project: layout, Tailwind classes, markup, interactions, extra props. The component licence allows changing it and shipping it inside the user's product.

- Keep the licence line at the top of the file. You may add the user's own notice next to it.
- Keep the file name and default export, so other files that import it still work.
- If the user later asks to update an edited copy, fetch the new version with `get_component` and merge it by hand. Never overwrite their edits.

## Tier 3: guardrails during any edit

These are the same rules as the `keep` list in `get_component` `porting`.

- **Reduced motion:** keep the `prefers-reduced-motion` branch. With it on, the item shows a still or shortened version.
- **Cleanup:** every listener, observer, timer and animation frame the effect starts stops in its cleanup. A WebGL item also releases its context.
- **Keyboard and ARIA:** keep the roles, names, keys and focus order.
- **Contrast:** body text at least 4.5:1, large text and controls at least 3:1, in light and dark. Text on a light surface uses a soft dark ink, never pure black.
- **One WebGL component per screen** (`webgl: true` in `get_component`).
- **Timing:** keep the durations and easing unless the user asks for another feel.

Incorrect: a new effect with no cleanup and no reduced-motion check.

```tsx
useEffect(() => {
  const id = setInterval(tick, 16);
  window.addEventListener('scroll', onScroll);
}, []);
```

Correct:

```tsx
useEffect(() => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  let raf = requestAnimationFrame(function loop() {
    tick();
    raf = requestAnimationFrame(loop);
  });
  window.addEventListener('scroll', onScroll, { passive: true });
  return () => {
    cancelAnimationFrame(raf);
    window.removeEventListener('scroll', onScroll);
  };
}, []);
```

## Screens that look made by a person

- Use the app's own data: real names, dates, amounts and states. No lorem ipsum, made-up figures or +12% trends.
- One primary action per view. In a pair (Save and Cancel), make the difference with a prop the item owns, such as `variant="solid"` and `variant="ghost"` at the same `size`, not with a class name the app may not style.
- Motion confirms a change or shows where something went: 150 to 300 ms, nothing looping on a working screen.
- Khmer text: set `lang="km"`, give it room (line height about 1.6 or more) and no letter spacing.
