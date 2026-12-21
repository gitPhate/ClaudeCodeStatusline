# Claude Code Statusline

**Source is `statusline.ts`.** Edit it, then run `npm run build` (typechecks with tsc, bundles with esbuild into the committed `statusline.js`). The command stays `node statusline.js` — no TS at runtime. Below, "`statusline.js`" means the compiled output.

This repo (`C:\Development\ai\ClaudeCodeStatusline\statusline.js`) is the source of truth, but Claude Code actually runs its live copy from `C:\Users\gabriele.ricci\.claude\statusline.js`.

**Any non-temporary edit to `statusline.js` must be applied to both copies** — the repo file and the running copy at `C:\Users\gabriele.ricci\.claude\statusline.js` — so they never drift out of sync. Temporary/experimental edits used only to test something in the moment don't need to be mirrored.

**Versioning** is the user's call: edits leave `SCRIPT_VERSION` as it is, and commits don't mention a bump, until the user asks for one. The constant sits near the top of the `.ts` (semver `major.minor.patch`), checkable at runtime via `node statusline.js --version`. When asked to bump — patch for bug fixes, minor for new/enhanced behavior, major for breaking changes to config or output format — keep the number identical across both copies, same as the rest of the file.

**Releasing** is the user's call too: finish at the commit, and cut a release only when the user asks for one, without proposing it. When asked, release the version in `SCRIPT_VERSION`:

1. Tag the commit that bumped the version: `git tag -a vX.Y.Z <commit> -m "vX.Y.Z"` and `git push origin vX.Y.Z`.
2. Draft the changelog by hand from the commits since the previous tag (`git log --format="%H %s%n%b" <prev-tag>..vX.Y.Z`) — don't rely on `gh release create --generate-notes` alone, since this repo has no PRs and it only produces a bare compare link.
3. Create the release with the hand-written changelog, then append the `--generate-notes` compare link at the end so the raw diff link is still available:
   ```bash
   gh release create vX.Y.Z --title "vX.Y.Z" --notes "$(cat <<'EOF'
   ## Changelog

   - <bullet per notable change since the last tag>

   **Full Changelog**: https://github.com/gitPhate/ClaudeCodeStatusline/compare/<prev-tag>...vX.Y.Z
   EOF
   )"
   ```
