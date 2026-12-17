# GitHub Profile README — Next Level

## Package contents
- `README.md`: profile README, ready to become the root README of `PedroLandgraf/PedroLandgraf`.
- `assets/banner/header.svg`: custom dark/cyan banner.
- `assets/projects/*.svg`: custom decorative project covers. These are not dashboard screenshots; each links to the real project repository from the README.
- `.github/workflows/snake.yml`: optional GitHub Actions workflow that generates the contribution snake SVG on the `output` branch.

## Publish safely
1. Create a branch, for example `feat/profile-readme-next-level`, from `main`.
2. Replace the root `README.md` with this package's `README.md`.
3. Add the `assets/` directory.
4. Add `.github/workflows/snake.yml` if you want the contribution animation. This workflow needs Actions enabled and repository permission to write contents. It publishes the generated SVG to a branch named `output`.
5. Open a pull request and inspect the rendered README before merging.

## Notes
- The README uses English, matching the existing profile README and the international portfolio positioning.
- No LinkedIn profile was added because the exact profile URL has not been verified.
- AI is described as an evolving area of exploration, not as an established professional specialization.
- The stats cards, profile-view counter, and contribution snake depend on third-party services / GitHub Actions. If any external service is unavailable, remove or replace that image block without affecting the rest of the profile.
