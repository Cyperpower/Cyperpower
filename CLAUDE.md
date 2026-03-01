# CLAUDE.md

This file provides guidance for AI assistants (like Claude) working in this repository.

## Repository Overview

**Cyperpower/Cyperpower** is a special GitHub profile repository. GitHub renders the `README.md` from this repository directly on the owner's public profile page at `github.com/Cyperpower`.

- **Type**: GitHub profile README repository
- **Purpose**: Personal profile presentation on GitHub
- **Primary branch**: `master`
- **Single file**: `README.md`

## Repository Structure

```
/
└── README.md   # GitHub profile README — rendered on github.com/Cyperpower
```

There is no source code, build system, test suite, or package manager configuration in this repository.

## Development Workflow

### Making Changes

1. Edit `README.md` directly — it is the only file that matters for the profile display.
2. Commit with a clear message describing what was changed or added.
3. Push to `master` to publish the changes to the public profile.

```bash
git add README.md
git commit -m "Update profile README"
git push origin master
```

### Previewing Changes

GitHub renders the `README.md` as the profile page. You can preview Markdown locally with any Markdown viewer, or push to a feature branch and check the raw diff before merging to `master`.

## README Conventions

- Write in standard GitHub-flavored Markdown (GFM).
- Keep the file friendly, concise, and up to date.
- Common sections for a GitHub profile README:
  - Brief introduction / bio
  - Current interests or projects
  - Technologies and skills
  - How to reach / contact
  - Pronouns (optional)
  - Fun fact (optional)
- Badges, GitHub stats widgets, and shields.io badges are commonly used and render well.
- Animated GIFs and images must be hosted at a publicly accessible URL.

## Key Facts for AI Assistants

- **Do not add source code, package.json, or other project files** unless the owner explicitly requests turning this into a code project.
- **Do not create new directories** — this repo is intentionally flat (one file).
- **Do not add a `.gitignore`** — there is nothing to ignore.
- The `README.md` content is the entire deliverable; treat it as the production artifact.
- Changes pushed to `master` are immediately live on the public GitHub profile.

## Git Remote

- Remote: `origin` → `http://local_proxy@127.0.0.1:26024/git/Cyperpower/Cyperpower`
- Default branch: `master`
