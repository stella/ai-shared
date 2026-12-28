## Frontend

### UX & Brand

- Use semantic design tokens (for example, `bg-muted`, `text-foreground`, and
  `border`) instead of raw colour values.
- Use the design system's primitives instead of native controls; where none exists,
  prefer semantic elements over ARIA roles.
- Use a component's variants and sizes; add a variant instead of restyling it
  through `className`. Spacing around the component stays the caller's.
- When using statically scanned utility CSS, do not construct class names dynamically
  (for example, `` `bg-${token}-200` ``). Use an explicit class map or a style backed
  by CSS custom properties.

### UI Architecture

- No nested ternaries (`no-nested-ternary`); extract conditional UI into a small
  component that returns early.
- Subscribe to the smallest state slice a view needs. Broad subscriptions cause
  unrelated state changes to rerender the view.
- Return minimal data from endpoints and mutations. Response types should contain only
  what callers consume; do not add fields speculatively for completeness.

### Review the rendered interface

Inspect wide and narrow screenshots in each supported writing direction.
Make each pass separately.

1. **First glance.** Look away after a second. Can you name the one thing
   the screen is about?
2. **Visual weight.** Squint until the words blur. A few groups should
   stand out, each with a clear priority.
3. **Alignment.** Count the starting edges of text blocks. Reuse two or
   three edges across the layout.
4. **Spacing.** Keep related items close. Check gaps left by short columns
   and controls that disappear.
5. **Emphasis.** Reserve the accent for the main action and at most one
   other focus. Remove badges, repeated labels and decoration where the
   action and its consequences remain clear.
6. **States.** Inspect empty, loading and error screens, long content and
   crowded lists. Capture each state.
7. **Collisions.** Check for overlap, clipping and unintended horizontal
   scrolling at each width and in each direction.
