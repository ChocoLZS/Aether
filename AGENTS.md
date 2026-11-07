# Local development and deployment rules

- Use the `local-dev` branch as the deployment branch. Check it out before preparing a deployment.
- Keep `local-dev` current with `origin/main`: fetch the latest `origin/main` and merge it into `local-dev` while preserving local commits.
- `local-dev` may be pushed to `ChocoLZS/Aether`. Never open a pull request to `origin`.
- Squash merge our feature changes into `local-dev`. The squash commit title must include `(local-feature)`, for example: `fix(local-feature): describe the change`.
- Build and publish deployment images from `local-dev` using the commit SHA as the image tag: `ghcr.io/chocolzs/aether:<commit-sha>`.
