# Homebrew Python CLI Release Guide

Here is a complete, step-by-step summary of the entire lifecycle for distributing a Python CLI tool via a custom Homebrew tap with pre-compiled "bottles". 

This is the exact architecture used for `socattui`.

---

### Phase 1: Preparing your Main Code Repo
Before Homebrew can package your tool, it needs a stable release.
1. **Manage Dependencies:** Ensure your project is packaged properly (e.g., using `pyproject.toml` with `hatchling` or `setuptools`).
2. **Release a Version:** Bump your version number in your code.
3. **Tag and Push:** Create a git tag (e.g., `git tag v1.0.0`) and push it to GitHub. This tells GitHub to permanently freeze that version into a source `.tar.gz` download file.

---

### Phase 2: Creating the Homebrew Tap
A "Tap" is just a dedicated GitHub repository that holds Homebrew instructions (called Formulae) for your tools.
1. **Create the Repo:** Create a repository named `homebrew-<something>`.
2. **Generate Templates:** Run `brew tap-new <your-username>/<your-repo-name>` to locally generate the standard `.github/workflows/tests.yml` and `publish.yml` templates. Copy these to your repository.
3. **Write the Formula:** Create a file at `Formula/<toolname>.rb`. This Ruby script tells Homebrew where to download your source `.tar.gz` and provides its SHA256 checksum for security.
4. **Generate Python Dependencies:** Because Homebrew creates a strict, isolated virtual environment, use `homebrew-pypi-poet` to generate a `resource` block for *every single dependency* your app uses and paste them into the formula. 

---

### Phase 3: Automated Release Workflow (Zero-Touch)
Releases are automated end-to-end across `SocatTUI` and `homebrew-socattui`:

#### One-Time Setup (in `Leung-Kam-Ho/SocatTUI`)
1. Enable **Settings → Actions → General → Workflow permissions → "Allow GitHub Actions to create and approve pull requests"**.
2. Create a **Fine-Grained PAT** scoped to `Leung-Kam-Ho/homebrew-socattui` with **Contents (Read & Write)** and **Pull requests (Read & Write)**.
3. Add it to `Leung-Kam-Ho/SocatTUI` under **Settings → Secrets and variables → Actions** as `HOMEBREW_TAP_TOKEN`.

#### Every Release
1. Commit changes to `SocatTUI` using [Conventional Commits](https://www.conventionalcommits.org/) (`fix: ...` for patch, `feat: ...` for minor).
2. `release-please` automatically opens and maintains a Release PR that bumps `pyproject.toml` and updates `CHANGELOG.md`.
3. **Merge the Release PR.** Everything after that runs automatically:
   - `release-please` creates the `vX.Y.Z` tag and GitHub Release.
   - `bump-homebrew` computes the new tarball SHA256 and opens a PR in `homebrew-socattui`.
   - `brew test-bot` builds macOS and Linux bottles on that PR.
   - `brew pr-pull` triggers automatically once `brew test-bot` succeeds, uploads the bottles to GitHub Releases, updates the `bottle do` block in `Formula/socattui.rb`, and merges the PR to `main`.

> **Note:** If you add or upgrade Python dependencies in `pyproject.toml`, remember to refresh the `resource` blocks in `Formula/socattui.rb` (using `homebrew-pypi-poet`) before merging. You can still trigger `brew pr-pull` manually via **Actions → brew pr-pull → Run workflow** if needed.

---

### Phase 4: User Installation
Once the bot merges the PR, the release is live. 

1. **Add the Tap:** The user runs `brew tap <username>/<tap-name>` (and `brew trust` if it's their first time).
2. **Install:** They run `brew install <toolname>`.
3. **The Result:** Because your formula now has a `bottle` block, Homebrew skips the slow compilation process, downloads the pre-built bottle from GitHub Packages, unzips it, and the tool is installed and ready to use in **2 seconds**.