# Kotlin coding guidelines

These guidelines apply to all Kotlin code we write, regardless of target platform.
Android-specific conventions do not belong in this document.

## Coding guidelines

We follow the official [Kotlin coding conventions].

## Linting and formatting

All code is formatted with [ktfmt] using `kotlinLangStyle` and the [editorconfig] in the
[mullvadvpn-app repository] is a reference configuration. We'll typically use additional
linters such as [detekt], but that can differ on a project basis.

Also see the [main page] for general file format standards to follow.

## Comments and documentation

Code should be self-explanatory. Before adding a comment, consider whether a better name
or a smaller function would remove the need for it.
  - **Comments**: Explain why, not what. Use them for things the code cannot express,
  such as workarounds, non-obvious constraints, or links to relevant issues.
  - **KDoc**: Only add KDoc when the name and signature do not tell the caller enough. For
  example, describe side effects, varying platform behaviour, thrown exceptions, or the
  meaning of `null`. Never use regular comments instead of KDoc to document class,
  function, or property declarations.
  - **Style**: Write full sentences that start with a capital letter and end with a period.
  A comment may also end with a URL, without a trailing period.

## CI

All repositories containing Kotlin should have a CI pipeline that fails on compilation errors,
formatter diffs, detekt findings, and test failures before code is merged to the main branch.

[Kotlin coding conventions]: https://kotlinlang.org/docs/coding-conventions.html
[ktfmt]: https://github.com/facebook/ktfmt
[detekt]: https://detekt.dev/
[mullvadvpn-app repository]: https://github.com/mullvad/mullvadvpn-app
[editorconfig]: https://github.com/mullvad/mullvadvpn-app/blob/main/android/.editorconfig
[main page]: ./README.md
