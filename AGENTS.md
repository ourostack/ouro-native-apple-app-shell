# Agent Notes

This repo is the source of truth for shared native Ouro app-shell behavior.

- Put app identity, release/update policy, About/What's New surfaces, shortcut
  discovery, shared settings chrome, utility-window presentation, and reusable
  AppKit/SwiftUI shell mechanics here first.
- Keep app-specific domain behavior in the consuming app. Use that app's shell
  adapter only for values/actions that connect app state to shell primitives.
- When a consumer needs the same native-app behavior twice, move the primitive
  here before expanding app-local code.
- Run `scripts/check-shell-boundary.sh --selftest`, `swift test -Xswiftc
  -warnings-as-errors -Xswiftc -strict-concurrency=complete`,
  `scripts/ui-surface-probe.sh`, and `scripts/check-coverage.sh` before pushing.

## Interfaces follow Ouro UI

**[Interfaces follow Ouro UI](https://github.com/ourostack/.github/blob/main/agents/interfaces-follow-ouro-ui.md).** Every screen a person uses is built from Ouro HX, every door an agent uses is declared once with `ouro-actions` and checked by the Ouro AX X-ray in CI, Ouro is taken from its release tags (never copied by hand) and kept within a day of them, and what Ouro lacks is fixed in Ouro first.

**Asked to create a new app, site or service, separate from this repository's own?** Open [what a new app starts with](https://github.com/ourostack/.github/blob/main/agents/new-app-stack.md) before you answer. In your first reply, name the choices it lists and say which of them, if any, it marks as still open, even if you also have to ask what the app does or where it goes; leave out only the parts you know it won't have. A new app doesn't take this repository's stack by default. Running, changing or splitting up what is already here isn't a new app.

## Shipping an app to the App Store

An app built on this package that offers a third-party login (Google, GitHub and so on) shows Sign in with Apple first, full width, before those buttons and any password form, on every platform. App Review rejected Spoonjoy for Mac 1.0 under Guideline 4.8 when it sat last. Follow [App Store submission](https://github.com/ourostack/.github/blob/main/agents/app-store-submission.md) and run `apple-distribution-kit review login-services --root .` in the app's CI ([the kit manual's CI step](https://github.com/ourostack/apple-distribution-kit/blob/main/docs/manual.md#pre-submission-guideline-48-login-services)).
