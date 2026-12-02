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

## Planned: drop the Dockerfile patch entirely

The baked URL is a stopgap. Cap already carries the URL to the browser at
runtime: `app/Layout/AppProviders.tsx` is a server component that reads
`WEB_URL` per request and passes it through `PublicEnvContext`, which client
components read with `usePublicEnv()`. `ShareHeader`, `ShareLinkDialog` and
`AuthOverlay` already do this and are correct no matter what was baked.

Five client components bypass that channel and read
`buildEnv.NEXT_PUBLIC_WEB_URL` directly, so only they depend on the build-time
value:

- `app/s/[videoId]/_components/ShareableLinkLimitOverlay.tsx`
- `app/s/[videoId]/_components/PasswordGate.tsx`
- `app/s/[videoId]/_components/AccessStates.tsx`
- `app/s/[videoId]/_components/PendingRecordingShare.tsx`
- `components/LinkifiedText.tsx`

Switching those five to `usePublicEnv()` makes the image URL-agnostic, so a URL
change becomes an `.env` edit instead of a rebuild, and `apps/web/Dockerfile`
can go back to matching upstream.

Do this once the stack is confirmed working at the baked URL, as its own commit,
and send it upstream as a PR. It reads as a bug fix rather than a fork-specific
change.

## Syncing with upstream

```bash
git fetch upstream
git checkout main
git merge --ff-only upstream/main
git push

git checkout selfhost
git rebase upstream/main
git push --force-with-lease
```

Rebase, so `selfhost` stays `upstream/main` plus the two delta commits and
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

GitHub disables Actions on new forks. Upstream has 27 workflows, most of which
fire on push to `main` or on a schedule and are useless here. Enable Actions,
then disable everything except `fork-release.yml`:

```bash
gh api -X PUT repos/kaliatech/Cap/actions/permissions \
  -F enabled=true -f allowed_actions=all

gh api repos/kaliatech/Cap/actions/workflows --jq '.workflows[] | select(.path != ".github/workflows/fork-release.yml") | .id' \
  | xargs -I{} gh api -X PUT repos/kaliatech/Cap/actions/workflows/{}/disable
```

Re-run the disable loop after an upstream merge that adds new workflows.

## Deployment

The compose stack, secrets, and reverse-proxy configuration live in the
`/docker` repository on kt022, under `/docker/cap`. They are kept out of this
fork so that upstream merges never touch deployment config.
