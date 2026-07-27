---
name: frontend-accessibility
description: Ensure interfaces are accessible and usable by everyone. Use whenever creating or modifying UI components.
---

# Frontend Accessibility

Follow WCAG 2.2 AA whenever practical.

## Keyboard

- [ ] Everything accessible via keyboard.
- [ ] Logical tab order.
- [ ] Visible focus indicator.
- [ ] No keyboard traps.

## Forms

- [ ] Labels associated with inputs.
- [ ] Helpful validation messages.
- [ ] Required fields identified.

## Screen Readers

- [ ] Buttons have accessible names.
- [ ] Icons include labels where needed.
- [ ] Images include meaningful alt text.
- [ ] ARIA only when semantic HTML is insufficient.

## Colors

- [ ] Don't rely on color alone.
- [ ] Maintain sufficient contrast.

## Verification

- [ ] Keyboard tested.
- [ ] Screen reader friendly.
- [ ] Contrast passes.
-````

---

# code-review.md

````markdown
---
name: code-review
description: Review code for readability, maintainability, correctness, and long-term quality. Use before merging changes or reviewing pull requests.
---

# Code Review

Review code beyond whether it "works."

## Readability

- [ ] Naming is clear.
- [ ] Functions are concise.
- [ ] Logic is easy to follow.
- [ ] Comments explain why, not what.

## Maintainability

- [ ] Avoid duplication.
- [ ] Follow project conventions.
- [ ] Keep files focused.

## Performance

- [ ] Avoid unnecessary renders.
- [ ] Avoid repeated API requests.
- [ ] Consider algorithmic complexity.

## Security

- [ ] Validate user input.
- [ ] Sanitize output where necessary.
- [ ] Protect sensitive information.
- [ ] No secrets committed.

## Testing

- [ ] Existing tests pass.
- [ ] New behavior tested.
- [ ] Edge cases considered.

## Verification

- [ ] Production ready.
- [ ] No obvious regressions.