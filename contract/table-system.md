# Table System Contract (Operational)

## Row types
1. Base row
- Entire row clickable (not just chevron)
- Shows only decision-critical fields
- Includes: Identifier + Status pill + 1 Primary inline action

2. Action row
- Same as base row
- Adds: Inline Approve/Reject/Route (or equivalent) as visible buttons

3. Expandable row
- Expands downward, pushes content (no overlay)
- Expanded content order:
  1) Summary
  2) Documents / AI insights
  3) Secondary actions

4. Batch mode
- Checkboxes appear only in batch mode
- Floating action bar appears (glass allowed)

## Prohibited
- Row detail modals as default path
- Horizontal scrolling
- Hiding primary actions behind menus
