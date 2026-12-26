---
name: principle-reuse-before-reimplementing
description: "Apply before adding or changing a general-purpose helper, parser, dependency, or abstraction that overlaps existing behavior. Decide what to reuse and where the behavior belongs."
user-invocable: false
---

# Reuse before reimplementing

First ask whether simplifying the caller removes the need. Prefer improving the module that owns the behavior, then a platform API, then an existing dependency. Research maintained alternatives before writing custom logic. If none fits, implement only the missing behavior and explain the gap.

These are preferences, not a fixed order or a requirement to add a package. Choose the smallest solution that preserves the contract and keeps ownership clear. Move a misplaced rule to its natural owner rather than copy it or introduce an import cycle. Call a suitable API directly. Add an adapter only when it translates a real boundary or enforces a shared policy.

Judge differences against the contract, not just the old implementation.

- Reject security regressions, even if a library makes them the default.
- Get explicit operator approval before changing a business rule or public contract.
- For a suspected legacy bug, show a failing input, the old result, and the expected behavior with its basis. Get explicit approval before changing that behavior. Add a regression test for the approved result.
- For equivalent internal changes, verify the affected behavior. No separate approval is needed.

If a complete replacement fails, check which parts the API can still own. One incompatible library does not rule out reuse. Compare another viable candidate or explain why none is available.
