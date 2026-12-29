# CI/CD Lab · Node.js and TypeScript

[![CI](https://github.com/IgorDWplp/cicd-lab-starter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/IgorDWplp/cicd-lab-starter/actions/workflows/ci.yml)

A small Express 5 service for exploring how a code change moves from a pull request to a deployment. The lab uses a real HTTP request to check the health endpoint and runs the same verification command locally and in GitHub Actions.

**Try it first** — run the app, check its health, then [replay a failed check](#replay-a-failed-check) on a separate branch.

## Quick start

Use Node.js 24.x with npm.

```sh
git clone https://github.com/IgorDWplp/cicd-lab-starter.git
cd cicd-lab-starter
npm ci
npm run dev
```

Open [the home page](http://localhost:3000/) to see the running version. In a second terminal, check the API.

```sh
curl http://localhost:3000/api/health
```

Expected response with HTTP 200

```json
{"status":"ok"}
```

| Route | Response |
| --- | --- |
| `GET /` | HTML with the current application version |
| `GET /api/health` | JSON confirming that the Express server can respond |

Both environment variables are optional. `PORT` defaults to `3000`. Set `APP_VERSION` to a trusted release label such as `1.0.0` to distinguish deployments. The page displays `development` by default.

## Verify a change

```sh
npm run verify
```

The [verify script](package.json) runs three commands in order and stops at the first failure.

| Command | What it checks |
| --- | --- |
| `npm run typecheck` | TypeScript checks the code without emitting files. |
| `npm test` | The Node.js test runner starts Express on a temporary local port and checks the health response status and JSON body. |
| `npm run build` | TypeScript compiles the application into `dist/`. |

The test starts and closes its own server. To try the compiled application after verification, stop the development server with Ctrl+C and run `npm start`.

## From pull request to deployment

```mermaid
flowchart TD
    A[Pull request targeting main] --> B{Verify}
    B -->|Fail| C[Fix and push to the same branch]
    C --> B
    B -->|Pass| D[Review and merge]
    D --> E[Push to main]
    E --> F{Verify again}
    F -->|Fail| G[Investigate or revert]
    F -->|Pass| H[Render auto-deploy if configured]
```

The [CI workflow](.github/workflows/ci.yml) runs on pull requests targeting `main` and pushes to `main`. Each run checks out the code on Ubuntu, sets up Node.js 24, installs locked dependencies with `npm ci`, and runs `npm run verify`.

To block merges when verification fails, make **Verify** a required status check in the GitHub ruleset for `main`. The workflow reports the result. The ruleset enforces it.

## Replay a failed check

The [endpoint experiment](https://github.com/IgorDWplp/cicd-lab-starter/pull/2) added a test for `GET /api/version` before the route existed. The test expected HTTP 200 and received 404. [The revert](https://github.com/IgorDWplp/cicd-lab-starter/pull/3) undid that change while preserving the commit history.

1. Create a practice branch with `git switch -c practice/health-check`.
2. In [the integration test](test/app.test.ts), temporarily change the request path from `/api/health` to `/api/missing`.
3. Run `npm run verify`. Find the expected and actual status codes. Which step did npm skip?
4. Restore the original path and rerun verification. Compare the output before and after the fix.

For a remote demonstration, push the failing change to the practice branch and open a pull request. Push the fix to the same branch to see the check run again. Leave branch protection enabled.

## Optional deployment on Render

Create a Node web service connected to this repository. Use these settings to wait for CI before each automatic deployment.

| Setting | Value |
| --- | --- |
| Branch | `main` |
| Build command | `npm ci --include=dev && npm run build` |
| Start command | `npm start` |
| Health check path | `/api/health` |
| Auto-deploy | After CI Checks Pass |

Render builds from source, so the build needs the TypeScript compiler in devDependencies. [The server](src/server.ts) listens on `0.0.0.0` and reads the port supplied by Render. After deployment, open the service URL and append `/api/health` to verify the response.

## Credits

Based on [CI/CD Made Simple: Build a Real Pipeline](https://www.youtube.com/watch?v=B7GM6F3BP6A) by Traversy Media.

License declared in [package.json](package.json) — ISC.
