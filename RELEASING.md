# Releasing @narraleaf/sound

GitHub Actions publishes @narraleaf/sound (`.github/workflows/publish.yml`): to npm through npm
trusted publishing, then the same tarball to GitHub Packages. Nobody needs an npm account, a token
or a 2FA code to release: anyone who can push to this repository can publish a version.

Both registries matter. NarraLeaf Studio installs the whole `@narraleaf` scope from GitHub
Packages, so a version that is only on npm breaks Studio's install.

## Publish a version

1. Bump `version` in `package.json` and commit it to `master` as `publish: X.Y.Z`.
2. Tag that commit and push both:

   ```sh
   git tag -a vX.Y.Z -m "@narraleaf/sound X.Y.Z"
   git push origin master vX.Y.Z
   ```

   Drafting a GitHub release with a new `vX.Y.Z` tag on `master` does the same.
3. The tag starts **Publish to npm** under Actions. It checks that the tag is `v` + the version in
   `package.json`, installs from `package-lock.json`, runs the tests, builds, packs once, and
   publishes that tarball to npm and to GitHub Packages. The version can take a few minutes to show
   on npm after the run is green.

A prerelease version goes out under the dist-tag named by its first identifier and leaves `latest`
alone: `1.1.0-beta.1` is published as `beta`, `1.1.0-rc.1` as `rc`, `1.1.0-0` as `next`.

narraleaf-react bundles this package into its own build. A Sound fix reaches games only once
narraleaf-react is built against the new version and released.

## Rehearse first

Actions > **Publish to npm** > **Run workflow**, on `master`. The run tests, builds and packs, gets a
publish token from npm, checks it can read the package on GitHub Packages, and uploads nothing.

## When a run fails

- **The tag does not match `package.json`.** Delete the tag (`git push origin :refs/tags/vX.Y.Z`
  and `git tag -d vX.Y.Z`), fix the version, tag again. Only move a tag whose version is not on npm
  yet.
- **npm did not issue a token** (ENEEDAUTH, E401, E403 or E404 in "Publish to npm"). The trusted
  publisher on npmjs.com (@narraleaf/sound > Settings > Trusted publishing) must name GitHub
  Actions, `NarraLeaf` / `Sound`, workflow `publish.yml`, environment `npm`, with npm publish
  allowed. Only an owner of the package on npm can change it. Then re-run the job.
- **GitHub Packages refused** ("cannot read" in the plan, or a failed mirror). On github.com,
  NarraLeaf > Packages > sound > Package settings > Manage Actions access must list
  `NarraLeaf/Sound` with the Write role. Then re-run the job.
- **"npm ci can only install packages when your package.json and package-lock.json are in sync".**
  Whoever changes `package.json`'s dependencies runs `npm install` and commits the updated
  `package-lock.json` with them.
- **"You cannot publish over the previously published versions".** That version is already on npm,
  and npm never takes a version number twice. Bump to the next one.
- **Anything passing** (the network, a registry). Re-run the job; each registry skips a version it
  already has, so nothing is published twice.

Keep the workflow's file name and its `npm` environment: npm trusts exactly those, and the
environment only lets `v*` tags and `master` through.
