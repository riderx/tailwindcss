<p align="center">
  <a href="https://tailwindcss.com" target="_blank">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tailwindlabs/tailwindcss/HEAD/.github/logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tailwindlabs/tailwindcss/HEAD/.github/logo-light.svg">
      <img alt="Tailwind CSS" src="https://raw.githubusercontent.com/tailwindlabs/tailwindcss/HEAD/.github/logo-light.svg" width="350" height="70" style="max-width: 100%;">
    </picture>
  </a>
</p>

<p align="center">
  A utility-first CSS framework for rapidly building custom user interfaces.
</p>

<p align="center">
    <a href="https://github.com/tailwindlabs/tailwindcss/actions"><img src="https://img.shields.io/github/actions/workflow/status/tailwindlabs/tailwindcss/ci.yml?branch=main" alt="Build Status"></a>
    <a href="https://www.npmjs.com/package/tailwindcss"><img src="https://img.shields.io/npm/dt/tailwindcss.svg" alt="Total Downloads"></a>
    <a href="https://github.com/tailwindlabs/tailwindcss/releases"><img src="https://img.shields.io/npm/v/tailwindcss.svg" alt="Latest Release"></a>
    <a href="https://github.com/tailwindlabs/tailwindcss/blob/main/LICENSE"><img src="https://img.shields.io/npm/l/tailwindcss.svg" alt="License"></a>
</p>

---

## Documentation

For full documentation, visit [tailwindcss.com](https://tailwindcss.com).

## Safe area utilities

Tailwind includes utilities for working with `env(safe-area-inset-*)` values on devices with display cutouts and home indicators.

```html
<header class="safe px-safe py-safe-4">...</header>

<main class="min-h-dvh-safe pb-safe">...</main>

<button class="right-safe bottom-safe mr-safe-4 mb-safe-4">Compose</button>
```

- `safe`, `safe-x`, `safe-y`, `safe-t`, `safe-r`, `safe-b`, and `safe-l` opt edges into the corresponding safe-area inset. Use the `*-none` variants to reset an edge back to `0px`.
- `inset-safe`, `top-safe`, `m-safe`, `p-safe`, `scroll-m-safe`, and `scroll-p-safe` add safe-area offsets to positioning, spacing, and scroll offset utilities. Inset utilities also support negative and fractional values like `top-safe-1/2`.
- `h-screen-safe`, `h-svh-safe`, `h-lvh-safe`, `h-dvh-safe`, plus the `min-h-*` and `max-h-*` variants, subtract the top and bottom safe area from viewport-height utilities.

Safe-area utilities intentionally map to physical screen edges (`top`, `right`, `bottom`, `left`) because `env(safe-area-inset-*)` reflects physical device boundaries.

## Community

For help, discussion about best practices, or feature ideas:

[Discuss Tailwind CSS on GitHub](https://github.com/tailwindlabs/tailwindcss/discussions)

## Contributing

If you're interested in contributing to Tailwind CSS, please read our [contributing docs](https://github.com/tailwindlabs/tailwindcss/blob/main/.github/CONTRIBUTING.md) **before submitting a pull request**.
