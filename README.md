# Pistolero Express — Astro Build

This project recreates the Pistolero Express single-page site from the Figma export using the [Astro](https://astro.build/) framework with Tailwind CSS.

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Build for production (optional):
   ```bash
   npm run build
   ```
4. Preview the production build:
   ```bash
   npm run preview
   ```

## Project Notes

- Static assets from the Figma bundle live in `public/img`.
- Language toggling is handled client-side by swapping visibility for English (`EN`) and Spanish (`ES`) copy.
- Tailwind utility classes power the layout; adjust theme colors in `tailwind.config.cjs` as needed.
- All sections are in `src/pages/index.astro`. Extract them into standalone components if you plan to grow the site.
# pistolero-astro
