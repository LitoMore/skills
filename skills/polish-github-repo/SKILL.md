---
name: polish-github-repo
description: Polish a GitHub repository's presentation, artwork, About metadata, community files, or project website previews and SEO. Also use to align .editorconfig and .gitattributes for cross-platform contributions. Leave README-only writing to write-readme.
---

# Polish a GitHub repository

Inspect the repository layout, project guidance, README and existing assets first. Follow the project's language and visual identity. Match the scope to the request.

- For a general makeover, review presentation, community documentation and any public project site. Prepare a README cover and GitHub social preview where missing. Flag gaps in contributor settings separately.
- For cross-platform formatting or line endings, follow [Contributor settings](references/contributor-settings.md) on its own. Include it in a full repository cleanup when requested.
- For a specific task, work only on that part. Keep reviews and recommendations read-only.

## README and community files

For substantial README writing, follow the local `write-readme` skill. If you can't find it locally, read and follow [its instructions on GitHub](https://raw.githubusercontent.com/LitoMore/skills/main/skills/write-readme/SKILL.md). If neither is available, continue with the guidance below.

Keep the purpose, quick start and most useful examples easy to find. Shorten a crowded README by moving development and contribution steps to `CONTRIBUTING.md` and release or maintainer procedures to `MAINTENANCE.md`, reusing existing equivalents. Preserve details, fix relative links and leave short links to the new destinations. End with `## License`, a blank line and the verified license name in plain text, without a link. Never guess a license.

Check the [GitHub community profile](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/about-community-profiles-for-public-repositories) and any inherited defaults before adding files. Prepare useful missing guidance or issue and pull request templates based on real workflows. Treat maintenance notes as project documentation. Ask for missing policy decisions before adding a code of conduct, security reporting channel or support commitments.

## Artwork

Look for a suitable directory such as `media/`, `docs/assets/` or an existing GitHub artwork folder. Use `.github/artwork/` as the fallback. Reuse suitable artwork and preserve earlier images and prompts when making variants.

- **README cover** — Prepare a wide banner that fits the README, for example `banner.webp` at 1600 × 400. Prefer WebP when it reduces file size and keeps text and fine details sharp. Embed it near the top with a relative path and meaningful alt text. Keep the project name accessible and check legibility at narrow widths and in light and dark themes.
- **GitHub social preview** — Compose a matching 2:1 image for sharing the repository URL. Aim for `social-preview.png` at 1280 × 640. Verify the actual dimensions, format (PNG, JPG or GIF) and size under 1 MB against [GitHub's guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview). Saving the file leaves the live preview unchanged. Give the upload path **Settings → Social preview → Edit → Upload an image**.

Inspect each export for misspellings, clipping and thumbnail readability. Save every generated image in the repository, including website artwork. Record the exact generation and edit prompts, reference paths, output filenames, dimensions and export steps in the existing prompt archive or a nearby `README.md`. Keep prompts out of the published site. If generation is unavailable, label proposed prompts as drafts and skip links to missing files.

## GitHub About and settings

Read the live description, topics and preview when accessible. Distinguish unknown values from empty ones. Draft a concise description and relevant [topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) grounded in the project. Keep the final set to 20 topics or fewer, each up to 50 lowercase letters, digits or hyphens. Topic names are public, even for private repositories.

For an existing setup, explain any suggested change, show the old and proposed description and list topic additions and removals. Ask which changes the user wants before replacing anything unless already explicitly authorized. A makeover request alone leaves live settings untouched. Apply only authorized changes, preserve unrelated values and verify the result on GitHub.

## Project website

For GitHub Pages or another public site, inspect the build, deployment URL and rendered HTML. Check titles, meta descriptions, canonical URLs, indexing directives and [Open Graph](https://ogp.me/) metadata. Respect intentional indexing restrictions. Use the existing framework or theme to fill gaps without duplicating tags.

Check `og:title`, `og:type`, `og:url`, `og:image` and `og:image:alt`. Reuse a suitable image or generate a site-specific version in the site's published assets. Use absolute public URLs, including any Pages project subpath. Verify the built HTML and image path. Leave unconfirmed deployment URLs open.

## Report the result

Check changed links and summarize changed files, moved content and verification results. Separate live changes from drafts, pending decisions and any remaining upload steps.
