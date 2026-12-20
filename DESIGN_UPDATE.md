# Finora visual upgrade

This is a separate upgraded copy of the original Finora source archive, not an update to the remote GitHub repository.

## Highlights
- Cursor-controlled ambient lighting and perspective tilt on the login artwork
- Floating CSS 3D-style finance card, rupee tokens, orbital rings and animated chart illustration
- Dashboard metric card tilt, responsive glass-like panels, refreshed charts, sidebar, forms and modal
- Existing dark/light theme and responsive layout retained
- Reduced-motion preference respected; no extra runtime dependency
- Existing frontend financial logic, API, database, authentication and deployment files retained

The login card's amount is illustrative, not a live balance.

## Apply to existing project
Keep your existing project, environment files, Git history, README, documentation and CI.
Copy only these two files over the matching paths:
- src/main.tsx
- src/style.css

Alternatively, run the complete project in this archive using npm ci and npm run dev. For real account mode configure your existing DATABASE_URL and JWT_SECRET privately. The local sample demo does not require a configured database. Never upload .env.

For submission, retain the previously prepared Markdown files and workflow in the existing repository; this archive does not replace them.

## Verification
npm install and npm run build successfully completed on 2026-12-20 (Node 24, Vite build). The build emitted a bundle-size warning, not a build failure. Interactive browser and authentication/database regression tests were not run on the upgraded version. Test demo mode, CRUD, navigation, theme, mobile layout, reduced-motion behavior and production deployment before submitting.

## Commit after verifying
git add src/main.tsx src/style.css
git commit -m "Upgrade Finora interface with responsive 3D motion"
git push origin main

Optional: commit the generated package-lock.json if adopting the tested dependency resolution.

## Midnight Jade refinement (latest)
- Replaced the purple palette with midnight blue, jade/teal accents and restrained gold highlights.
- Matched light mode to the new palette; added a theme switch directly to login.
- Retained pointer-follow lighting, 3D-style floating scene and reduced-motion support.
- Cash flow charts use separate named income and expense colors, with a visible legend.
- Monthly net savings card shows an actual computed savings rate when monthly income is positive; its progress bar is clamped between 0 and 100%.
- Spending categories retain their assigned color when other categories are filtered out.

The updated Vite production build succeeded; it reports the existing large-chunk warning. Browser, mobile and account-mode regression checks still need to be performed. This archive preserves the original backend.

## Frost Glass edition (latest)
- Dark theme: graphite materials, cobalt-blue controls and cool silver decorative rupee tokens.
- Light theme: pearl-white surfaces, champagne and bronze controls, warm golden 3D card and tokens.
- Both modes affect the login scene, charts, panels, navigation, modal and pointer-controlled ambient lighting.
- Original Finora dashboard with rounded translucent panels, floating sidebar, sticky translucent header and system-font typography.
- Mobile menu now has a dismissible backdrop and accessible expanded state; active navigation is announced.
- This is an original finance application design, not a reproduction of an Apple product.
- Production build succeeded on 2026-12-20. Existing large bundle warning remains; browser visual and authenticated account regression checks have not been performed.

## Ice Glass wallpaper edition (latest)
- Light mode now uses cool white, silver and ice-blue accents instead of warm bronze or gold.
- Graphite/cobalt dark palette remains intact. Its wallpaper layer is darker and less opaque.
- Original generated abstract glass wallpaper is included locally as src/assets/ice-glass-wallpaper.webp (~35 KB); no third-party image URLs or runtime calls.
- Wallpaper is applied in both login and dashboard backgrounds; cursor-follow ambient lighting and the floating 3D scene are retained.
- Production build passed; previous large JavaScript chunk warning remains. Actual interactive and account-mode testing and deployment remain pending.

When applying to the existing GitHub project, copy the entire src folder (including the new assets subfolder) rather than just the two source files. Keep the repository's existing README, required Markdown files, CI, environment configuration and Git history.
