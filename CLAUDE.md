# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This repo holds the UmmItOS organization profile. GitHub renders `profile/README.md` on https://github.com/UmmItOS. There is nothing to build, lint or test, and whatever is on `main` is live.

## Checking a change

Check every link and image. The columns are status, redirect count and final URL:

```bash
grep -oE 'https?://[^") >]+' profile/README.md | sort -u | xargs -P 8 -I{} curl -s -o /dev/null -L -m 20 -w '%{http_code} %{num_redirects} %{url_effective}\n' {} | sort
```

A redirect on a `github.com/UmmItOS/...` link means the repo was renamed. Update the link.

Render the page the way GitHub does:

```bash
gh api -X POST markdown -f mode=gfm -f text="$(cat profile/README.md)" > /tmp/profile.html
```

## Where the content comes from

The README describes other repos, so it goes stale when they change:

- **Requirements and installer behaviour**: `UmmItOS/UmmItOS`, default branch `master`. Its `CLAUDE.md` covers the design.
- **Logo**: loaded by raw URL from `UmmItOS/resources` (`main`). Moving the file or renaming the branch there breaks the profile.

Keep the install command as `bash <(curl ...)`. `setup.sh` reads its Y/N answers from stdin, so `curl ... | bash` breaks the prompts.

## Style

- Keep the README minimal: logo, one-line description, install command, requirements and links. Features, keys and screenshots belong in https://docs.ummit.dev.
- Keep each `<a>...</a>` on one line. Whitespace inside the link shows up as a stray underline.
- Commits follow Conventional Commits with a lowercase subject, such as `docs(profile): ...`.
