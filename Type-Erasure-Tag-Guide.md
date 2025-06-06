## Overview

Type erasure is a development optimization that allows for faster iteration cycles by bypassing full type checking during the build process. This can significantly reduce build times from ~20 minutes to much shorter cycles when making small changes.

## When to Use Type Erasure

**✅ Good use cases:**
- Quick iterations on logic changes
- Small bug fixes
- Rapid prototyping
- Testing business logic modifications

**❌ Avoid for:**
- Final testing before merge
- Complex refactoring involving type changes

## How to Enable

Add the `type erased` tag to your pull request to enable type erasure for that branch.

```
PR Title: Fix user authentication logic
Tags: type erased
```

## Important Limitations

### UI Breakage
- **Styles might not work properly** with type erasure enabled
- Layout and visual components may appear broken
- Component styling props may not function correctly

### Stability Issues
- Type erasure is considered **experimental/unstable**
- May cause unexpected runtime errors
- Not suitable for thorough testing

## Best Practices

1. **Use for quick iterations only** - Enable type erasure when you need to rapidly test small logic changes

2. **Disable before final testing** - Always remove the `type erased` tag before your final review and testing phase

3. **Test with full build** - Always do a complete build without type erasure before merging

## Troubleshooting

**If you see broken styles:**
- This is expected with type erasure enabled
- Remove the tag to see actual styling

**If you encounter runtime errors:**
- Type erasure may have missed type issues
- Remove the tag and run full type checking
- Fix any type errors that surface

---

**⚠️ Remember:** Type erasure is a development tool for speed, not accuracy. Always validate your changes with a full build before shipping.