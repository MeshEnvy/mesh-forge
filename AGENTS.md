# MeshForge

<!-- convex-ai-start -->
This project uses [Convex](https://convex.dev) as its backend.

When working on Convex code, **always read `convex/_generated/ai/guidelines.md` first** for important guidelines on how to correctly use Convex APIs and patterns. The file contains rules that override what you may have learned about Convex from training data.

Convex agent skills for common tasks can be installed by running `npx convex ai-files install`.
<!-- convex-ai-end -->

## Prototyping phase

MeshForge is in its prototyping phase. Do not code for backward compatibility. Prefer breaking changes.

## Package manager: Bun

This project uses **Bun** (`bun.lock`). Do **not** use `npm install`, `npm run`, or `npx` for local work or MeshForge CI unless there is no reasonable Bun equivalent.

- **Install:** `bun install`
- **Scripts:** `bun run <script>` (e.g. `bun run dev`, `bun run build`)
- **Convex CLI:** `bunx convex ...` (e.g. `bunx convex dev`, `bunx convex deploy`)
- **Other one-shot CLIs:** prefer `bunx <pkg>` over `npx`

If both `package-lock.json` and `bun.lock` appear, remove `package-lock.json` and standardize on Bun.

Sample vendored trees under `samples/projects/` may use their own package manager. Do not change those unless the task is explicitly about them.

## Commit messages

- Use Conventional Commits: `<type>(<scope>): <subject>` or `<type>: <subject>`.
- Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`, `revert`.
- Keep the subject line under 50 characters (including type/scope prefix).
- Use imperative mood and lowercase subject text.

Examples:

- `feat(flasher): add retry after connect failure`
- `fix(repo): handle missing branch metadata`

## Environment variables

Names only. Values are secrets: never commit them. The Convex dashboard and GitHub Actions secrets are separate stores. A name that appears in both must hold the same value.

Convex injects `CONVEX_SITE_URL`. `convex deploy` injects `VITE_CONVEX_URL` at build time. Do not add those to either secret list.

### Convex dashboard

| Name | Read by |
| --- | --- |
| `AUTH_GITHUB_ID` | Convex Auth |
| `AUTH_GITHUB_SECRET` | Convex Auth |
| `JWKS` | Convex Auth |
| `JWT_PRIVATE_KEY` | Convex Auth |
| `SITE_URL` | Convex Auth |
| `GITHUB_TOKEN` | `convex/actions.ts`, `repoScans.ts`, `repoTags.ts` |
| `CONVEX_BUILD_TOKEN` | `convex/http.ts` |
| `CLOUDFLARE_ACCOUNT_ID` | `convex/lib/r2.ts` |
| `R2_ACCESS_KEY_ID` | `convex/lib/r2.ts` |
| `R2_SECRET_ACCESS_KEY` | `convex/lib/r2.ts` |
| `R2_BUCKET_NAME` | `convex/lib/r2.ts` |

`CONVEX_ENV=dev` makes `dispatchRepoBuild` use workflow ref `develop`. Unset means `main`. Both use `.github/workflows/custom_build.yml`.

`CLOUDFLARE_ACCOUNT_ID` is the Cloudflare account id. `r2.ts` uses it as the R2 S3 endpoint host.

### GitHub Actions secrets

| Name | Workflow |
| --- | --- |
| `CLOUDFLARE_ACCOUNT_ID` | `custom_build.yml`, `deploy.yml` |
| `CLOUDFLARE_API_TOKEN` | `deploy.yml` |
| `CONVEX_BUILD_TOKEN` | `custom_build.yml` |
| `CONVEX_DEPLOY_KEY` | `deploy.yml` |
| `R2_ACCESS_KEY_ID` | `custom_build.yml` |
| `R2_SECRET_ACCESS_KEY` | `custom_build.yml` |
| `R2_BUCKET_NAME` | `custom_build.yml` |

Shared with Convex, same value: `CLOUDFLARE_ACCOUNT_ID`, `CONVEX_BUILD_TOKEN`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`.

When adding a variable, add the name here in the same change as the code that reads it.
