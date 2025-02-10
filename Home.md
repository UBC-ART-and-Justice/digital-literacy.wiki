The website was created with VitePress, and the Android app was built by adding Capacitor to the project. The website is hosted on Cloudflare pages.

Main site: [digital-literacy.pages.dev](https://digital-literacy.pages.dev/)

Preview site: [staging.digital-literacy.pages.dev](https://staging.digital-literacy.pages.dev/)

Both sites will automatically re-deploy when something changes on their corresponding branches. The main site watches for changes in the `main` branch, and the preview site watches for changes on `staging`.


# Workflow

- Anything being committed to `main` should go through `staging` first
- You can commit directly to `staging`, but ideally you should make a branch off of `staging` and use pull requests

# Development Setup

1. Clone the repository: https://github.com/UBC-ART-and-Justice/digital-literacy
2. `pnpm install` to install the dependencies
3. `pnpm docs:dev` to run a development server locally
4. You will see a link. Open that link in your browser