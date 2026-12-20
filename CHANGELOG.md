# Changelog

All notable changes to dagit.nvim are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/). The public surface is the Lua API in `require("dagit")`, the `:Dagit`
commands, the `<Plug>` mappings, the configuration keys, and the highlight groups.

## [Unreleased]

## [0.1.0] - 2026-12-20

First public release. Requires Neovim 0.10+, `git`, and a Nerd Font.

### Added

- `:Dagit` to open the repository's history in a horizontal split, with extra arguments passed to `git log`, plus
  `:Dagit refresh`, `:Dagit copy`, and `:Dagit close`.
- A colored commit graph with merge arrows, HEAD and branch badges in the lane color, tags, authors, and dates.
- Muted colors for branches that are not local, and a separate hash color for commits that are not on any remote.
- Commit filters for all, local, remote, and head, switched with `<Tab>` and `<S-Tab>`.
- `<CR>` and `z` to show a commit's description and changed files under its row.
- `<C-o>` to copy the full hash, `require("dagit").commit()` and `on_select` for other plugins, `<Plug>` mappings for
  every action, and `:checkhealth dagit`.
- Branch-drawing glyphs on Ghostty, Kitty, Contour, and Rex, with Nerd Font circles in other terminals.

[Unreleased]: https://github.com/skarchr/dagit.nvim/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/skarchr/dagit.nvim/releases/tag/v0.1.0
