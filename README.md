# expo-toaster 🍞

**A free, reusable GitHub Actions pipeline that builds your Expo / React Native
Android app — no EAS cloud build queue, no build credits, no paid plan.**

This repository is a **toaster**: it contains no app code and builds nothing by
itself. Your repository is the **bread**. You drop a ~10-line workflow file
into your app repo, and GitHub runs this recipe **inside your own repository's
context** — your runner, your Actions minutes, your secrets, your artifacts.

The trick is `eas build --platform android --local`: the exact same
open-source `eas-cli` toolchain that Expo's paid EAS cloud service uses, except
compilation happens on the free GitHub runner (which ships with the Android SDK
preinstalled) instead of Expo's build servers. The output APK/AAB is equivalent
to what an EAS cloud build produces.

## Isolation guarantees (why the toaster never sees your bread)

This is a [reusable workflow](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
(`workflow_call`), and GitHub enforces the boundaries structurally:

- Builds run in **your** repository's Actions environment. This repo's owner
  never receives your code, your `EXPO_TOKEN`, or your artifacts.
- Callers never see each other's builds — each caller's runs live only in that
  caller's Actions tab.
- This workflow **never modifies your project files**. No rewriting of
  `package.json` `"main"`, no overwriting `metro.config.js` — custom entry
  points and custom Metro configs keep working.
- Minimal permissions: the build job runs with `contents: read`. The optional
  release job inherits only what **you** grant on your calling job
  (`contents: write` is needed there when `create-release: true`).

Because you reference a tag (`@v1`) instead of copy-pasting YAML, fixes and
improvements ship to you centrally — your caller file never goes stale.

## Prerequisites (one-time, on your machine)

The build runs `eas build --local --non-interactive` on the runner. In
non-interactive mode `eas-cli` **cannot create anything it is missing** — it
can't link a new EAS project, and it can't generate a signing keystore. Those
two things have to exist in your Expo account before the first CI build, so do
this once locally. Every step is free.

1. **Create a free Expo account** at [expo.dev](https://expo.dev) and log in
   from your terminal:

   ```sh
   npm install -g eas-cli
   eas login
   ```

2. **Link your app to an EAS project.** In your app directory:

   ```sh
   eas init
   ```

   This creates the project on expo.dev and writes `extra.eas.projectId` into
   your `app.json` / `app.config.js`. Commit that change.

3. **Create `eas.json`** with the profile(s) you want to build. Either run
   `eas build:configure`, or commit this minimal file:

   ```json
   {
     "cli": { "appVersionSource": "local" },
     "build": {
       "preview": {
         "android": { "buildType": "apk" },
         "distribution": "internal"
       },
       "production": {
         "android": { "buildType": "app-bundle" }
       }
     }
   }
   ```

   `preview` produces an installable **APK** (what most people want for
   testing); `production` produces an **AAB** for the Play Store.

4. **Generate your Android keystore once, interactively.** Run:

   ```sh
   eas credentials --platform android
   ```

   choose your build profile (e.g. `preview`) → **Keystore: Manage everything
   needed to build your project** → **Set up a new keystore**, and accept the
   defaults. `eas-cli` generates the keystore and stores it in your Expo
   account. (Alternatively, one interactive `eas build --platform android
   --profile preview` — cloud or `--local` — creates it the same way.) Skipping
   this step is the #1 cause of a failed first CI build — see Troubleshooting.

5. **Commit your lockfile** (`package-lock.json`, `yarn.lock`, or
   `pnpm-lock.yaml`). The runner installs with a frozen lockfile and fails
   without one.

Check: your repo now contains `app.json` (or `app.config.*`) with a
`projectId`, `eas.json`, and a lockfile — and `eas credentials --platform
android` shows a keystore for your profile.

## Setup in 3 steps

1. **Push your Expo app repo to GitHub** (public repo = unlimited free build
   minutes; private also works, see the cost table).
2. **Add your Expo token as a secret.** From the same Expo account you used
   above:
   - Go to [expo.dev](https://expo.dev) → log in → **Account settings** →
     **Access tokens** → **Create token** (any name, e.g. `github-actions`).
   - In your app repo: **Settings → Secrets and variables → Actions →
     New repository secret**, name it `EXPO_TOKEN`, paste the token.
   - Why it's needed: during the build, `eas-cli` authenticates as you to
     fetch the Android keystore you created in the prerequisites (and the
     remote `versionCode`, if you use `"appVersionSource": "remote"`). The
     keystore stays in your Expo account; this repo never touches it.
3. **Add the caller file.** Copy
   [`examples/caller-minimal.yml`](examples/caller-minimal.yml) into your app
   repo as `.github/workflows/build.yml`:

   ```yaml
   name: Build Android APK

   on:
     workflow_dispatch:
     push:
       branches: [main]

   jobs:
     build:
       permissions:
         contents: write  # required for create-release: true; harmless otherwise
       uses: farabisiddique/expo-toaster/.github/workflows/build-android.yml@v1
       secrets:
         EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
   ```

Push (or hit **Run workflow**), wait ~10–15 minutes, and download your APK from
the run's **Artifacts** section (it's a zip containing `app-release.apk`).
Install it on a device with `adb install app-release.apk`, or copy it over and
open it — Android will ask to allow installs from unknown sources.

## Inputs

All inputs are optional and have sane defaults.

| Input | Type | Default | Description |
|---|---|---|---|
| `profile` | string | `preview` | The `eas.json` build profile to use. |
| `node-version` | string | `20` | Node.js version for the build. |
| `package-manager` | string | `auto` | `npm`, `yarn`, `pnpm`, or `auto` (detected from your lockfile: `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `package-lock.json` → npm). |
| `run-typecheck` | boolean | `true` | Run `npx tsc --noEmit` before building (auto-skipped when no `tsconfig.json` exists). |
| `run-doctor` | boolean | `false` | Run `npx expo-doctor` before building. |
| `artifact-name` | string | `app-release` | Base name of the output file and uploaded artifact. |
| `output-ext` | string | `apk` | `apk` or `aab`. **Must match what your profile produces** — see Requirements. |
| `create-release` | boolean | `false` | Attach the output to a GitHub Release (tag `v<app.json version>-build.<run number>`, auto-generated notes). Caller must grant `permissions: contents: write` — see [`examples/caller-full.yml`](examples/caller-full.yml). |
| `working-directory` | string | `.` | Directory containing the Expo app, for monorepos. |
| `retention-days` | number | `7` | How long GitHub keeps the uploaded artifact. |

**Secrets:** `EXPO_TOKEN` (required) — see setup step 2.

## Requirements

Everything from [Prerequisites](#prerequisites-one-time-on-your-machine),
plus:

- The profile's output format must match `output-ext`:
  `"buildType": "apk"` → `output-ext: apk`; an app-bundle profile →
  `output-ext: aab`.
- **Managed (Expo Go / dev-client) and bare projects both work.** `--local`
  runs the full `expo prebuild` pipeline on the runner, same as EAS cloud, so
  config plugins and local native modules are fine. If you have a committed
  `android/` directory it is used as-is.
- Your app must not need anything only a paid Expo plan provides — it
  doesn't; keystore storage and `eas init` are on the free tier.

## What does it cost?

| Your app repo | Cost |
|---|---|
| **Public** | **Free, unlimited** — GitHub Actions is free on public repos. |
| **Private (Free plan)** | 2,000 free minutes/month ≈ **~150 builds/month** at ~13 min each, then ~$0.008/min (a build ≈ $0.10). |
| EAS cloud (comparison) | Free tier ~30 builds/month, then paid plans. |

## Honest limitations

- **Android only.** iOS builds need macOS runners (10× the per-minute cost on
  private repos) and Apple code-signing — out of scope for this workflow.
- **Your keystore still lives in your Expo account.** `eas-cli` fetches it at
  build time; this is the standard managed-credentials flow. Fully
  Expo-independent signing (local keystore in GitHub secrets) is not covered
  here.
- **A cold build takes ~10–15 minutes** (full prebuild, Gradle downloading
  the world). Dependency and Gradle caches are kept between runs in your
  repo, which speeds up repeat builds, but don't expect CI to match a warm
  local machine. EAS cloud builds on paid tiers can be faster.
- The GitHub-hosted runner is a shared 4-core machine — very large apps may
  build slowly.

## Troubleshooting

**"Build profile 'X' does not exist in eas.json"** — the `profile` input must
name a key under `build` in your `eas.json`. The error message lists the
profiles that were found.

**"The EXPO_TOKEN secret is missing or empty"** — the secret isn't set in your
repo, is named differently, or your caller file doesn't pass it through
(`secrets: EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}`). Note: secrets are not
available to workflows run from forks' pull requests.

**"Generating a new Keystore is not supported in --non-interactive mode"** —
your Expo account has no Android keystore for this app yet. Run
`eas credentials --platform android` locally once (prerequisite step 4) to
create it, then re-run the workflow. The workflow can't do this for you:
non-interactive `eas-cli` will never create credentials.

**"EAS project not configured" / "Run eas init" / no `projectId`** — the app
isn't linked to an EAS project. Run `eas init` locally, commit the
`extra.eas.projectId` it writes into `app.json` / `app.config.*`, and push.
The preflight step catches the `app.json` case before the build starts.

**"You must be logged in" / "Not authorized" from eas-cli** — the
`EXPO_TOKEN` belongs to a different Expo account (or organization) than the
one that owns the EAS project. Create the token from the account shown by
`eas whoami` in the directory where you ran `eas init`.

**Out-of-memory / Gradle daemon killed** — the build already sets
`NODE_OPTIONS=--max_old_space_size=4096`. If Gradle itself runs out of memory,
add to your app's `android/gradle.properties` (bare workflow) or via a config
plugin: `org.gradle.jvmargs=-Xmx4096m`.

**Output file not produced / wrong extension** — your profile's
`android.buildType` doesn't match `output-ext` (e.g. profile builds an
app-bundle but `output-ext` is `apk`). Align the two.

**"The nested job 'release' is requesting 'contents: write', but is only
allowed 'contents: read'"** — i.e.:

> Error calling workflow '.../build-android.yml@v1'. The nested job 'release'
> is requesting 'contents: write', but is only allowed 'contents: read'.

You are calling a pre-fix version of this workflow (the release job used to
declare `contents: write`, which GitHub validates against your grant even when
the job is skipped). Re-run so `@v1` resolves to the current tag, and add to
your calling job:

```yaml
permissions:
  contents: write  # required for create-release: true; harmless otherwise
```

**"error parsing called workflow ... workflow was not found"** — the `uses:`
path is wrong or unreachable. Check, in order: the path is exactly
`farabisiddique/expo-toaster/.github/workflows/build-android.yml@v1` (a
copied placeholder like `OWNER/REPO/...` causes exactly this error); the ref
after `@` exists (`v1` is a tag on this repo — `@main` also resolves but is
unsupported, see Versioning); and the workflow repo is accessible (this repo
is public; if you fork it privately, your org must allow access to it under
Settings → Actions).

**Release job fails with a 403 at runtime** — same cause as the nested-job
error above: your calling job's `GITHUB_TOKEN` is read-only (the default on
new repos). Grant `permissions: contents: write` on the calling job. See
[`examples/caller-full.yml`](examples/caller-full.yml).

## Versioning policy

- **Pin `@v1`** in your caller file. `v1` is a **moving major tag** (the same
  scheme `actions/checkout@v4` uses): it is re-pointed to each
  backward-compatible fix and improvement, so pinned callers receive fixes
  automatically.
- Each release also gets an **immutable** tag — `v1.0.0`, `v1.0.1`, … — that
  never moves. Pin one of those instead if you want byte-identical behavior
  forever.
- Breaking changes (renamed inputs, changed defaults) will ship as `v2` with
  migration notes — your `@v1` caller keeps working.
- **Never pin `@main`** — it may break under you at any time.

## Examples

- [`examples/caller-minimal.yml`](examples/caller-minimal.yml) — the 10-line
  starter.
- [`examples/caller-full.yml`](examples/caller-full.yml) — every input
  overridden, plus a release-enabled variant (build on PRs, build + GitHub
  Release on pushes to `main`).

## License

[MIT](LICENSE). Contributions welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md).
