# Portfolio handoff for Claude Code

## Bring in local work before publishing

The live Yummo Adventures changes through `a6f690c` are already on `origin/main`. Start with the current remote branch and incorporate the owner's unpublished edits. Most of the site, including the project data, renderers, CSS, and interactions, lives in `website/index.html`. Replacing that whole file from an older checkout can discard fixes across the portfolio.

1. In the checkout with the unpublished work, inspect the remote, branch, working changes, and local commits.

   ```sh
   git remote -v
   git status --short --branch
   git fetch origin main
   git log --left-right --oneline origin/main...HEAD
   git diff HEAD
   git ls-files --others --exclude-standard
   ```

2. Keep the original checkout intact as a backup. From it, create a separate review worktree based on the fetched `origin/main`. Choose a fresh branch name and path if the example is already in use.

   ```sh
   git worktree add -b claude/yummo-review ../portfolio-yummo-review origin/main
   ```

3. In the review worktree, bring over the intended local commits and file edits. Cherry-pick relevant commits in order and selectively apply uncommitted edits. Copy new assets individually and compare files already on `origin/main` before replacing them. For overlapping edits in `website/index.html`, preserve the current project layout and apply the intended local change to the relevant block, style, or function. Ask the owner about any conflict where the desired result is unclear. Keep the original checkout until the review is complete.
4. Review `git diff --check`, `git diff --cached`, and `git diff origin/main...HEAD` as applicable. Preview from the repository root with `python3 -m http.server 3000` and open `http://localhost:3000/website/#kids-app`. Check at desktop and mobile widths. Before an authorized push to `main`, fetch again and run `git merge-base --is-ancestor origin/main HEAD`. If it fails, reconcile the new remote commits first. Use a normal fast-forward push and avoid force-pushing `main`.
5. After pushing, check the GitHub Pages deployment for the new commit and verify the expected result on the live page. [Yummo Adventures](https://lulocreative.github.io/portfolio/website/#kids-app)

## Published Yummo Adventures layout

The project route is `#kids-app`. In `website/index.html`, the `kids-app` entry in `SEGS` defines the sequence through `visual.blocks`, and `renderVisual` renders those blocks.

- The hero fills the container with `website/cenovis/img/top_hero.png`. The title is split into two lines. The shared top navigation and project bar stay above scrolling content.
- **The Project** opens with a **Cenovis Kids** heading and supplement introduction. The case-study MP4 spans the page, starts at `00:01`, and uses `website/kids/yummo-case-study-poster.jpg`.
- **Meet Sally and Sammy** uses standard case-study body typography. Its sketch-to-colour animation scrubs and moves with scrolling. It uses the transparent `website/kids/outline-to-colour-alpha.webm` derived from the original MP4, with `website/kids/outline-to-colour-poster.webp` as the static image. The site uses that static image when reduced motion is enabled.
- `website/cenovis/img/wide_2.png` appears edge to edge as a static sprite sheet. It has no lightbox or zoom behavior.
- The **Vitamin C** block fills the former blank row. It has a dark teal background, cream text, and the story line “In the world, Sally sneezes.” The copy is to the right of the animation on desktop and below it on mobile. The SVG at `website/cenovis/characters/animations/vitamin-c-shield.svg` contains the two staggered blinks, bobbing shield, twinkling stars, and rotating glow, with a reduced-motion state.
- The page ends with the **Made by hand** block and next-project navigation. Earlier removals include the **The Idea** panel, the purple enemy screenshot, the standalone **Candy Rocks** section, the four individual game panels, the colour palette, the enemy character sheet, and the bottom Sally and Sammy image. Some original assets are still in the repository, so use the current block sequence when deciding what belongs on the page.
