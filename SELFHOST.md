# Self-hosting fork

This fork exists to build and publish Cap container images to
`ghcr.io/kaliatech`, so self-hosted deployments pull images instead of cloning
this repo and building on the host.

Upstream is `CapSoftware/Cap`. This fork tracks it closely and carries as small
a delta as possible.

## Branches

| Branch     | Contents                                                |
| ---------- | ------------------------------------------------------- |
| `main`     | Exact mirror of `upstream/main`. Fast-forward only.      |
| `selfhost` | `main` plus the fork delta. Default branch. Builds here. |

`main` never carries local commits, so GitHub's "Sync fork" button is always
safe on it. `selfhost` is the default branch so that `workflow_dispatch` shows
up in the Actions UI, which GitHub only offers for workflows present on the
default branch.

## The delta

Two files, and that is deliberate — a small delta keeps upstream merges cheap.

- `.github/workflows/fork-release.yml` — new file, so it can never conflict.
- `apps/web/Dockerfile` — two lines, turning the hardcoded
  `ENV NEXT_PUBLIC_WEB_URL` into an `ARG` with the same default.

Everything else needed to run Cap (compose file, secrets, proxy config) lives
with the deployment, not here.

### Why the Dockerfile change is needed

Next.js inlines `NEXT_PUBLIC_*` variables into the client bundle at build time.
Upstream's Dockerfile pins `NEXT_PUBLIC_WEB_URL` to `http://localhost:3000`, so
the official image ships that value to browsers no matter what `WEB_URL` is set
to at runtime. Five client components read it, including the "home" links on
share pages.

Setting `WEB_URL` in the repo-root `.env` does not fix this. `dotenv` will not
overwrite a variable the Dockerfile already set with `ENV`, and Next inlines
`NEXT_PUBLIC_WEB_URL` rather than `WEB_URL`.

The change keeps the same default, so a plain `docker build` behaves exactly as
upstream does.

## Dropping the Dockerfile patch

The baked URL is a stopgap. Cap carries the URL to the browser at runtime
already: `app/Layout/AppContexts.tsx` is an async server component that reads
`WEB_URL` per request and passes it through `PublicEnvContext`, which client
components read with `usePublicEnv()`.

Five share-page client components used to bypass that channel and read
`buildEnv.NEXT_PUBLIC_WEB_URL` directly. That was fixed upstream in
[#3768](https://github.com/CapSoftware/Cap/pull/3768), merged 2026-12-25, so
those five are now URL-agnostic.

That is not yet enough to drop the patch. `apps/web/utils/helpers.ts` exports
`classNames`, which dozens of client components import, and the same module
evaluates at import time:

```ts
export const allowedOrigins = [buildEnv.NEXT_PUBLIC_WEB_URL, ...];
```

So the baked value still reaches client bundles. `allowedOrigins` is only read
by server-side CORS code and webpack may drop it from the client graph, which
would make the patch removable, but that has not been verified against a real
build.

To settle it: build the image without the patch, then grep the emitted client
chunks under `.next/static` for `localhost:3000` and check whether any hit sits
on a path a browser actually runs. Until then the patch stays, and the cost of
keeping it is one line of conflict surface per sync.

## Syncing with upstream

```bash
git fetch upstream
git checkout main
git merge --ff-only upstream/main

# GitHub registers upstream's new workflows only once they are pushed, and
# they arrive enabled. Switch Actions off across both pushes so neither can
# start them.
gh api -X PUT repos/kaliatech/Cap/actions/permissions -F enabled=false

git push

git checkout selfhost
git rebase upstream/main
git push --force-with-lease

gh api repos/kaliatech/Cap/actions/workflows --paginate \
  --jq '.workflows[] | select(.path != ".github/workflows/fork-release.yml") | .id' \
  | xargs -I{} gh api -X PUT repos/kaliatech/Cap/actions/workflows/{}/disable
gh api -X PUT repos/kaliatech/Cap/actions/permissions -F enabled=true -f allowed_actions=all
```

Tag the release only after Actions is back on, or the release build will not
start.

Disabling Actions around both pushes is the part that is easy to get wrong. A
new upstream workflow does not exist for GitHub until a push carries it, so it
cannot be disabled in advance, and most of upstream's workflows trigger on push
to `main`. Disabling one afterwards is too late; it has already started. Both
branches carry upstream's workflow files, so both pushes register new ones. On
2026-12-29 `Windows CLI Studio` arrived on the `main` push and had to be
cancelled mid-run, and three more appeared on the `selfhost` push.

Rebase, so `selfhost` stays `upstream/main` plus the delta commits and
never accumulates a merge commit per sync. Two consequences. It force-pushes
the fork's default branch, which is safe here because nothing else tracks it.
And the release tags stop being ancestors of `selfhost`; they still resolve to
valid commits, so `git checkout selfhost-2026.11.05.1` still gives the exact
tree that built that image.

The only file that can conflict is `apps/web/Dockerfile`, and only if upstream
touches that one `ENV` line. Keep the `ARG` plus `ENV` pair and take whatever
else upstream changed.

## Releasing images

Tag `selfhost` and push the tag:

```bash
git tag selfhost-2026.11.04
git push origin selfhost-2026.11.04
```

That builds and pushes, for `linux/amd64` only:

- `ghcr.io/kaliatech/cap-web:selfhost-2026.11.04` and `:latest`
- `ghcr.io/kaliatech/cap-media-server:selfhost-2026.11.04` and `:latest`

The public URL baked into the web client comes from the `CAP_WEB_URL` repository
variable. Set it once:

```bash
gh variable set CAP_WEB_URL --body https://cap.example.com
```

A manual run (`gh workflow run fork-release.yml`) accepts `tag` and `web_url`
inputs to override both, and `latest=false` to publish without moving `:latest`.

Changing the public URL means rebuilding, because the value is compiled into the
client bundle.

## Actions

GitHub disables Actions on new forks. Upstream has 37 workflows, most of which
fire on push to `main` or on a schedule and are useless here. Enable Actions,
then disable everything except `fork-release.yml`:

```bash
gh api -X PUT repos/kaliatech/Cap/actions/permissions \
  -F enabled=true -f allowed_actions=all

gh api repos/kaliatech/Cap/actions/workflows --jq '.workflows[] | select(.path != ".github/workflows/fork-release.yml") | .id' \
  | xargs -I{} gh api -X PUT repos/kaliatech/Cap/actions/workflows/{}/disable
```

The sync procedure above runs this loop with Actions switched off, which is
what keeps a newly arrived upstream workflow from firing on the `main` push.

## Deployment

The compose stack, secrets, and reverse-proxy configuration live in the
`/docker` repository on kt022, under `/docker/cap`. They are kept out of this
fork so that upstream merges never touch deployment config.
