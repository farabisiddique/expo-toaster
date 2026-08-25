# Contributing

Thanks for helping keep the toaster working!

## Ground rules

- **Never modify caller project files.** The reusable workflow must not write
  to, rewrite, or patch anything in the caller's repository (no `package.json`
  edits, no `metro.config.js` overwrites). This is the project's core promise.
- **Plain YAML + bash only.** No custom JS actions, no external services,
  nothing callers must install. Everything must run on stock `ubuntu-latest`.
- **Treat all inputs as untrusted.** Pass workflow inputs into shell steps via
  `env:` and quote them in bash — never interpolate `${{ inputs.* }}` directly
  into `run:` scripts.
- **Pin third-party actions** to at least a major version tag.
- **Backward compatibility:** anything released under `v1` must keep working
  for existing callers. Renaming an input or changing a default is a `v2`.

## Workflow

1. Fork, branch, make your change.
2. CI runs `yamllint` and `actionlint` on every PR — run them locally if you
   can (`actionlint` also shellchecks the embedded bash).
3. If you change build behavior, test it from a real caller repo pointing at
   your branch (`uses: you/expo-toaster/.github/workflows/build-android.yml@your-branch`)
   with at least one of npm / yarn / pnpm.
4. Open a PR describing what changed and which package managers / scenarios
   you tested.

Bug reports with a link to a failing public Actions run are the fastest to fix.
