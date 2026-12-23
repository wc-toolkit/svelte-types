# @wc-toolkit/svelte-types

## 1.0.6

### Patch Changes

- 356be50: Move `@wc-toolkit/cem-generator` from `dependencies` to an optional peer dependency (`^1.0.0`). The generator plugin only uses the generator's types, so projects now use their own generator instead of a second, older copy.

## 1.0.5

### Patch Changes

- 9a5aaea: Avoid mutating input manifests, add Svelte global intrinsic element augmentation, resolve generated imports, and support CSS-only elements and event payload types.

## 1.0.4

### Patch Changes

- 1512b37: Support generating valid Svelte types from CSS-only custom element declarations in a Custom Elements Manifest.

## 1.0.3

### Patch Changes

- adbaf67: Keep Svelte type generation from mutating the source Custom Elements Manifest.

## 1.0.2

### Patch Changes

- 5e8456d: Add a `cem-generator` plugin for generating Svelte types from the finalized CEM.

## 1.0.1

### Patch Changes

- 1ff63ca: Fix the README asset URL for the Svelte package image.

## 1.0.0

### Major Changes

- b6dd9fe: Initial release
