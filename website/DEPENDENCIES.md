# Website dependency security

## Verification

Use the pinned pnpm version from `package.json` and Node 26.15.1 (`.node-version`):

```sh
pnpm install --frozen-lockfile
pnpm audit
pnpm test
pnpm type-check
pnpm build
pnpm test:build
```

CI runs all of these checks. No audit advisories are ignored and audit failures
are not suppressed. Also review GitHub Dependabot: the npm audit response does
not necessarily include every GitHub advisory, especially prerelease packages.
A clean audit is not proof that all GitHub alerts have been resolved.

## Temporary transitive overrides

Farm core and CLI are pinned to `0.1.0-beta.104`. Their dependency constraints
still resolve vulnerable packages. The root overrides are restricted to the
affected version lines, leaving H3 1.x and the bundled Vite 8 build unchanged.

| Package | Selected version | Reason |
| --- | --- | --- |
| `@ai-sdk/provider-utils` 4.x | 4.0.33 | Fix GHSA-866g-f22w-33x8 without moving to AI SDK 7 dependencies |
| `h3` 2.0.1 prereleases | 2.0.1-rc.18 | Fix the six H3 advisories through GHSA-q5pr-72pq-83v3 |
| `sharp` | 0.35.4 | Fix GHSA-f88m-g3jw-g9cj and GHSA-rgj7-g3m4-5g8c |
| `undici` 7.x below 7.30.1 | 7.30.1 | Fix GHSA-3wwx-pv8p-q78v, GHSA-9fm3-97px-rjf6, GHSA-55wc-3pg8-jfw6 and the other 7.29 advisories |
| `srvx` | 0.11.13 | Fix GHSA-p36q-q72m-gchr |
| `uuid` | 11.1.1 | Fix GHSA-w5hq-g745-h8pq while keeping CommonJS support for Sequelize |
| `vite` 7.x | 7.3.7 | Fix the Vite and launch-editor alerts and remove vulnerable esbuild 0.21; satisfy Nitro's Vite 7 peer |
| `vite-rolldown` (Farm core's `npm:vite` alias) | 8.1.6 | Farm pins 8.1.5; fix the same Vite and launch-editor alerts |
| `yaml` 2.x | 2.8.3 | Fix GHSA-48c2-rrv3-qjmp |
| `zod` 4.x below 4.6.6 | 4.6.7 | Fix the zod <4.6.6 advisory (Scalar OpenAPI parser and MCP server pin older 4.x) |
| `fast-uri` 3.x | 3.1.9 | Fix GHSA-xhq7-xmqj-769h, GHSA-333x-w4r6-6crp and related fast-uri advisories |
| `satori` | 0.33.5 | Fix the satori <0.33.5 advisory; `@vercel/og@0.11.1` pins 0.25.0 |
| `fflate` 0.7.x | 0.7.5 | Fix GHSA-px8p-9vwx-vf98 (reached through satori) |
| `vite` 8.3.x below 8.3.7 | 8.3.8 | Fix GHSA-p4f5-76q4-ffq7; Farm core pins 8.3.4 |
| `glob` 9.x to 14.0.5 | 14.0.9 | Fix GHSA-qxr8-q827-836c and GHSA-c6wh-w8c3-cv3g (TypeORM, reached through Farm's ORM runtime) |
| `minimatch` 7.x to 11.0.7 | 11.0.12 (glob 14.0.9 selects 11.0.18) | Fix GHSA-cf2h-pxjq-68xw and GHSA-c859-jr93-m5j4 |
| `mongodb` below 7.9.0 | 7.10.0 | Fix GHSA-qmhq-mh7j-xr7c, GHSA-77w5-j825-v4qm and GHSA-c5cf-gf4q-92vj. Farm's ORM adapters only peer on `mongodb` ^6, so pnpm no longer installs it; the site uses no database |

Review these overrides when upgrading Farm; remove them only when the upstream
dependency graph selects safe versions without them. Keep the frozen lockfile
and run the runtime tests on dependency changes.

## Compatibility patches

Two small patches allow the security upgrades without changing the framework or
website UI:

- `sharp@0.35.4.patch` exports `sharp/package.json` again. Farm's Vercel packaging
  code reads it to copy Sharp and its native dependencies. The patch changes
  no image-processing code. The build test performs a PNG encode/decode using
  Sharp from the final serverless function, not the development dependency tree.
- `nitro@3.0.1-alpha.0.patch` updates three H3 internal method names (`~request`,
  `~findRoute`, `~getMiddleware`) to the pinned patched H3 release. It retains
  request context and middleware behavior. The runtime tests check SSR and 404
  responses; the prerender test catches builds that silently emit no homepage.

The Nitro patch is **compatibility only**, not a fix for the two advisories below.
Remove both patches when Farm supports patched dependencies natively.

## Remaining Nitro alerts — not dismissed

As of this cleanup, `nitro@3.0.1-alpha.0` still falls within two moderate GitHub
advisory ranges:

- [GHSA-9phm-9p8f-hw5m](https://github.com/nitrojs/nitro/security/advisories/GHSA-9phm-9p8f-hw5m): wildcard route-rule open redirect.
- [GHSA-5w89-w975-hf9q](https://github.com/nitrojs/nitro/security/advisories/GHSA-5w89-w975-hf9q): wildcard route-rule proxy scope bypass.

Both are fixed in `nitro@3.0.260429-beta`. That release moved builder exports
from `nitro` to `nitro/builder` and removed `nitro/runtime`, which Farm currently
imports and generates in its server bundle. It is not a drop-in override.

This site currently configures only the Vercel deployment target, has one static
page, and defines no wildcard redirect or proxy route rules. The advisories'
documented route-rule prerequisites are therefore absent in this configuration.
This is an exposure assessment, **not** a claim that Nitro is patched.

Do not add redirect/proxy route rules until Farm supports a fixed Nitro release
or a separately reviewed backport is tested. Keep these GitHub alerts open and
track the upstream-compatible Nitro upgrade as the remaining security follow-up.

The updated lockfile is intended to address 16 of the original 18 alerts,
including all five high-severity alerts. Confirm GitHub's rescan after merging;
do not infer alert closure from a local `pnpm audit` result.
