# 0019 Mobile apps: Expo, a shared TypeScript core, direct APK installs

**Context:** the `mobile` profile is "proposed" and assumes a store release. Fooddex is the first
mobile app: Android and web, for one household, installed without the Play Store. Expo renders
native components, so it cannot use `@bitsandbricks/ui` (Mantine).

**Decision:**
- Mobile apps use React Native with Expo. The web app stays on the standard (Vite, Mantine).
- Both import one TypeScript core package in the repo: types, zod schemas, the API client,
  translations and token values. Screens are written per platform.
- Distribution may be a store or a **direct install**: a signed APK attached to the GitHub release
  by the shared release workflow, an in-app check against the latest release, and Expo updates
  for JavaScript-only changes. The signing key lives in the `release` environment.

**Consequences:** the [profiles](../profiles/README.md) table and `profiles/mobile.toml` say so;
the profile stays "proposed" until Fooddex ships its first release. `@bitsandbricks/tokens` needs a
React Native export ([UI and brand](../blocks/ui-and-brand.md)).
