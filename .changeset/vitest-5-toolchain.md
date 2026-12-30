---
"peirad": patch
---

Security: the test toolchain moves from vitest 2.1.9 to 5.1.2, which brings vite 8 and clears the critical advisory against vite's network-exposed development server (GHSA-p4f5-76q4-ffq7) with the tinypool, @vitest/mocker, esbuild and semver ones beside it. `@types/node` moves from 22.10.2 to 22.20.8, which vite 8 asks for. Development dependencies only: the published package is unchanged.
