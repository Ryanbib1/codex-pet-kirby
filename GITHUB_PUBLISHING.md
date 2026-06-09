# Publishing To GitHub

This repo is ready to publish as an open-source GitHub project.

Suggested repository name:

```text
codex-pet-kirby
```

Suggested repository description:

```text
An original pink star-buddy Codex pet with installable spritesheet assets.
```

Suggested topics:

```text
codex codex-pet pet spritesheet webp mascot
```

## Check What Will Be Published

```bash
git status --short --ignored
```

Before pushing, make sure no secrets, tokens, API keys, private screenshots, or unrelated local files are staged.

The important files to publish are:

```text
README.md
LICENSE
NOTICE.md
CONTRIBUTING.md
CHANGELOG.md
GITHUB_PUBLISHING.md
pet/
docs/
```

The local `run/` folder is intentionally ignored. It contains generated build intermediates and QA files that are useful locally but noisy in a public repo.

## Option A: Publish With GitHub CLI

Install and authenticate GitHub CLI first if needed:

```bash
gh auth login
```

Then publish the current local repo:

```bash
git add README.md LICENSE NOTICE.md CONTRIBUTING.md CHANGELOG.md GITHUB_PUBLISHING.md .gitignore pet docs
git commit -m "Initial release of kirby Codex pet"
gh repo create codex-pet-kirby --public --source=. --remote=origin --push
```

## Option B: Publish With Git Commands

Create an empty public repo on GitHub named `codex-pet-kirby`, then connect this local repo:

```bash
git add README.md LICENSE NOTICE.md CONTRIBUTING.md CHANGELOG.md GITHUB_PUBLISHING.md .gitignore pet docs
git commit -m "Initial release of kirby Codex pet"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/codex-pet-kirby.git
git push -u origin main
```

If you prefer SSH:

```bash
git remote add origin git@github.com:YOUR_USERNAME/codex-pet-kirby.git
git push -u origin main
```

## Release Checklist

- GitHub README renders `docs/contact-sheet.png`
- Preview GIFs render in the README table
- `pet/pet.json` points to `spritesheet.webp`
- `pet/spritesheet.webp` validates as RGBA `1536x1872`
- License and notice are visible before making the repo public
