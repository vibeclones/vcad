# vcad (Vibeclones mirror)

Hosted snapshots of the browser build of [vcad](https://github.com/ecto/vcad), open-source parametric CAD by Municipal Robotics. vcad is now a Mac app, and its author shut down the web editor at [vcad.io](https://vcad.io/) on 2026-11-10; this repo keeps snapshots of the browser editor open-able so the timeline can still be explored. The code is theirs (Apache-2.0).

- Latest: `/vcad/latest/`
- A specific snapshot: `/vcad/v<snapshot>/`
- Snapshot list: `/vcad/versions.json`

vcad publishes no numbered web releases, so each snapshot is named after the date and short hash of an upstream commit that touched `packages/app`, for example `v2026.10.16-ab12cd3`. They are built with the project's own vite build, using the prebuilt WebAssembly kernel committed upstream, with these differences:

- `VITE_VCAD_RETIREMENT_REDIRECTS=0`, the project's own switch, keeps the editor where a production build would show a shutdown notice.
- `vite-plugin-top-level-await` is taken out of the build, because with it the page stays blank.
- The kernel preload address in `index.html` points into the copy instead of the site root.

Sign-in, cloud sync and AI features are not configured in these copies. A scheduled workflow builds a new snapshot when the app changes upstream; older ones are built on request.
