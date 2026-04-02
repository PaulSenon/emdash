# Image Architecture Reset Plan

## Summary

EmDash already has partial responsive image support, but the current image path is split across too many concepts and components:

- `EmDashImage.astro`
- `Image.astro`
- `EmDashMedia.astro`
- `ImageEmbed`
- local media rendering
- media providers that may return `getSrc()`, `srcset`, or `sizes`

This makes the system hard to reason about.

The new direction is:

1. one canonical image resolution pipeline
2. one canonical image rendering pipeline
3. one canonical place for `srcset` and `sizes` logic
4. one normalized image source shape
5. optional image delivery service layered on top of source images

This plan intentionally separates the work into two steps:

1. clean up the architecture without changing behavior
2. add image service support on top

## Latest Conversation Takeaways

### What already exists

- EmDash already has responsive image logic in `EmDashImage.astro`.
- `emdash/ui` `Image` already generates `srcset` from breakpoints when it has a `getSrc()` function.
- Cloudflare Images already works as a media provider that exposes transformable image URLs via `getEmbed().getSrc()`.
- That means provider-backed responsive images already exist today.

### What is currently wrong

- The image path is split between `EmDashImage`, `Image`, and `EmDashMedia`.
- `EmDashMedia.astro` renders images directly from provider embed output instead of reusing the same image pipeline.
- `ImageEmbed` mixes two different abstraction levels:
  - provider/runtime image source data
  - final HTML image props like `srcset` and `sizes`
- `srcset` and `sizes` ownership is unclear.
- `sizes` defaults are generic and not expressive enough.
- Local/default media has historically not had a clean transform-capable delivery model.

### What should be true going forward

- The image component should own responsive image HTML concerns.
- Providers and adapters should provide image sources and optional URL builders, not final responsive HTML decisions.
- `srcset` and `sizes` should be built in one place.
- A single normalized image object should support:
  - external URLs
  - local/default media
  - provider-backed media
- Image delivery service support should be optional and layered on top.

## Problem Statement

EmDash needs a single clear image path.

Today there are multiple overlapping image concepts with unclear responsibility boundaries. This creates confusion for contributors and users, especially when trying to extend the system for responsive images across local/default media, external URLs, and provider-backed images.

## Goals

1. Define one canonical image source abstraction.
2. Define one canonical image rendering path.
3. Centralize `srcset` and `sizes` generation.
4. Support local, external, and provider-backed images through the same resolution pipeline.
5. Support an optional image service on top of resolved image sources.
6. Keep the API readable and self-explanatory.

## Non-Goals

1. Do not redesign non-image media rendering in this cleanup.
2. Do not redesign upload/storage behavior in Step 1.
3. Do not add real resizing in Step 1.
4. Do not broaden `mediaProviders` into a catch-all image delivery abstraction.

## Core Design Principles

### One place for responsive HTML logic

There must be a single place where EmDash computes:

- `src`
- `srcset`
- `sizes`
- default breakpoints
- default loading behavior
- placeholder behavior

This should live in the image rendering layer, not in provider implementations.

### One place for image source resolution

There must be a single normalization step that accepts any image input and resolves it into a consistent internal image source shape.

Inputs may include:

- local/default `MediaValue`
- provider-backed `MediaValue`
- external URL strings
- future plain image objects

### One optional delivery layer on top

After an image source is resolved, EmDash may optionally route it through an image service.

This image service may apply to:

- local/default media by default
- external URLs only if explicitly allowed
- provider-backed images only as a fallback if the provider does not expose `getSrc()`

## Target Architecture

## 1. Normalized image source

Introduce a single internal image source shape for rendering.

Illustrative shape:

```ts
interface ResolvedImageSource {
	kind: "local" | "provider" | "external";
	src: string;
	alt?: string;
	width?: number;
	height?: number;
	placeholder?: {
		blurhash?: string;
		dominantColor?: string;
	};
	getSrc?: (opts: { width?: number; height?: number; format?: string }) => string;
	meta?: Record<string, unknown>;
}
```

This is the only image-source shape the rendering layer should consume.

## 2. Canonical image renderer

There should be one canonical image renderer that takes a resolved image source and produces final `<img>` props.

That renderer owns:

- breakpoint logic
- `srcset`
- `sizes`
- placeholder styling
- loading defaults
- fallback behavior

`emdash/ui` `Image` should be the public image entrypoint.

## 3. Generic media renderer should not invent a second image path

`EmDashMedia.astro` should remain the generic media component for:

- images
- videos
- audio
- component embeds

But for images, it should reuse the canonical image pipeline rather than directly trusting provider-authored `srcset` and `sizes`.

That means image rendering should not diverge depending on whether the user imported `Image` or `Media`.

## 4. Providers should provide image sources, not responsive HTML

Media providers should resolve to normalized image source data.

They may provide:

- `src`
- optional `getSrc()`
- dimensions
- alt text
- provider metadata

They should not be the canonical owners of responsive `srcset` or `sizes` policy.

## API Direction

Public config should remain readable.

Preferred direction:

```ts
emdash({
	image: {
		adapter: sharpImage(),
		breakpoints: [640, 768, 960, 1280, 1600],
	},
})
```

This keeps the mental model clear:

- `storage`: where originals live
- `mediaProviders`: optional alternate media sources
- `image`: how EmDash CMS images are rendered and optionally delivered

## Step 1: Clean The Mess Without Changing Behavior

### Objective

Refactor image architecture so there is one coherent image path, while preserving current behavior.

### Requirements

1. Introduce a normalized internal image source type.
2. Introduce a single shared image resolution function.
3. Introduce a single shared image rendering function or utility for final image props.
4. Keep `emdash/ui` `Image` as the canonical public image component.
5. Make `EmDashMedia.astro` reuse the same image resolution/rendering pipeline for images.
6. Keep current Cloudflare Images provider behavior working.
7. Preserve current local/default image behavior.
8. Preserve existing placeholders.
9. Preserve current public API as much as possible.

### Key cleanup decisions

1. Split current `ImageEmbed` responsibilities.
2. Stop treating provider-returned `srcset` and `sizes` as the canonical responsive path.
3. Move `srcset` and `sizes` generation into one shared place.
4. Ensure both `Image` and `Media` image rendering go through the same implementation.

### Likely code touchpoints

- `packages/core/src/components/EmDashImage.astro`
- `packages/core/src/components/Image.astro`
- `packages/core/src/components/EmDashMedia.astro`
- `packages/core/src/media/types.ts`
- `packages/core/src/media/local-runtime.ts`
- `packages/core/src/media/provider-loader.ts`
- new internal image resolution utilities under `packages/core/src/image-*` or similar

### Definition of done for Step 1

1. There is one shared internal image resolution path.
2. There is one shared internal responsive image prop generation path.
3. `EmDashMedia` uses the same image logic as `Image` for image embeds.
4. Existing local and provider-backed images still render correctly.
5. No user-facing behavior change is intentionally introduced.

## Step 2: Add Image Service Support On Top

### Objective

Add an optional image service layer that can transform resolved image sources without changing the normalized image pipeline from Step 1.

### Requirements

1. Add `image.adapter` config.
2. The image adapter may provide transformed URLs for resolved image sources.
3. Local/default media should be eligible by default.
4. External URLs should only be eligible if explicitly allowed.
5. Provider-backed images should only use the image adapter when the provider does not already expose `getSrc()` or when explicitly configured.
6. Breakpoints remain owned by the image rendering layer.
7. The image adapter should only provide transformed URL generation and request handling, not responsive HTML policy.

### Expected shape

Illustrative config:

```ts
emdash({
	image: {
		adapter: sharpImage(),
		breakpoints: [640, 768, 960, 1280, 1600],
	},
})
```

### Image adapter responsibilities

The adapter should control:

- allowed source hosts / prefixes
- transform URL generation
- request handling if needed
- integration with a backing image server or CDN

The adapter should not own:

- `srcset` policy
- `sizes` policy
- placeholder policy

### Example adapter targets

- local/node Sharp-based image server
- Cloudflare image resizing adapter
- future ecosystem adapters

### Packaging direction

If the adapter depends on runtime infrastructure such as Sharp, it should live outside `packages/core`.

For example:

- `@emdash-cms/image-sharp`
- `@emdash-cms/image-cloudflare`

Each package can export the EmDash adapter config helper plus any matching runtime implementation.

## Plugin Consideration

Plugins are not the right primary home for this feature.

Why:

- plugin routes live under `/_emdash/api/plugins/...`
- plugin APIs are modeled as plugin endpoints, not first-class image delivery infrastructure
- `mediaProviders` are source-oriented, not delivery-oriented

Plugins may still be useful later for ecosystem extensions, but the core image path should not depend on the plugin route model.

## Open Questions For Step 2

1. Should provider-returned `srcset` and `sizes` be removed entirely, or retained only as an internal escape hatch?
2. Should provider-backed sources be allowed to opt into adapter-based delivery explicitly?
3. How should `sizes` be configurable globally versus per-component?
4. Should a plain external image object be accepted without an `id`, and if so what should the public type be?

## Recommended Next Action

Do Step 1 first.

Do not add more image service behavior until the internal image path is reduced to one coherent model.

Once Step 1 lands, Step 2 becomes much smaller and much safer because the image adapter only needs to plug into one normalized image source flow.
