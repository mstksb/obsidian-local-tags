# Development

Use Node.js 24 and npm. The repository includes its dependency lockfile so installs can be reproduced.

## Install and check

```sh
npm ci --ignore-scripts
npm run check
```

When moving a checkout between operating systems or CPU architectures, run
`npm ci --ignore-scripts` in the target environment to install its esbuild binary.

`npm run check` checks formatting, validates release metadata, runs the official Obsidian
ESLint rules and automated tests, then type-checks and builds the distribution. The check
workflow and release workflow both call this command.

ESLint is pinned to 9.39.5 to satisfy the official plugin's current transitive peer
dependencies. npm reports this ESLint version as unsupported. Revisit the pin when those
dependencies declare support for ESLint 10.

Use individual commands when investigating a specific change:

| Command                | Purpose                                                                                                                    |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `npm run lint`         | Check plugin source, package metadata, manifest, and license with the official Obsidian ESLint rules and fail on warnings. |
| `npm test`             | Run the automated behavior and tooling tests.                                                                              |
| `npm run format:check` | Check formatting without rewriting files.                                                                                  |
| `npm run build`        | Type-check the source and build the minified distribution.                                                                 |

Tests focus on documented behavior, input/output boundaries, editing state, and DOM results. These checks run without launching Obsidian. Their success does not establish that actual application input, focus, or theme appearance has been verified.

Tested with Obsidian 1.15.1 on macOS.

## Language conventions

Use English by default for UI labels, user-facing messages, source comments, test descriptions, and documentation. Examples should use English wording. Focused Unicode tests may contain non-English input when it is needed to verify supported text.

The README and usage guide are the documentation exception: maintain English, Japanese (`ja`), Simplified Chinese (`zh-CN`), Traditional Chinese (`zh-TW`), Spanish (`es`), Brazilian Portuguese (`pt-BR`), and German (`de`) versions. Keep `README.md` and `docs/usage.md` as the English sources, with translations in `README.<locale>.md` and `docs/usage.<locale>.md`. When the source changes, update the corresponding translations in the same change and retain the language-navigation links. Each translated README must link to the usage guide in the same language.

Translate explanatory prose and image descriptions, while preserving product names, actual UI labels, commands, configuration keys, and code examples. A translated UI-label explanation may accompany its exact label. Documentation translations do not expand the plugin's UI language support or imply that tag recognition, input methods, or other runtime behavior have been verified in every documentation language. Other repository documentation remains English by default.

Tag-panel search controls and the no-results message support Japanese and English, following Obsidian's language setting. This is an explicit exception to the default English UI convention. Keep regression descriptions and general fixtures in English; use focused Japanese input data to check Unicode search.

## Source layout

| Location        | Responsibility                               |
| --------------- | -------------------------------------------- |
| `src/main.ts`   | Register and connect the plugin to Obsidian. |
| `src/domain/`   | Tag parsing, indexing, and navigation.       |
| `src/editor/`   | Editor integration and editing state.        |
| `src/styling/`  | Per-note decoration, configuration, and UI.  |
| `src/services/` | Document services, search, and navigation.   |
| `tests/`        | Behavior, DOM, and tooling checks.           |
| `scripts/`      | Build and release helpers.                   |

Keep expectations based on documented behavior. A test should detect a meaningful regression rather than repeat each line of an internal function's implementation.

## Build output

The parser shares read-only Markdown syntax trees for identical source text, retaining at most two versions for the original and comment-masked text. Consumers must not modify these trees. Tag candidate arrays and their entries remain independent between parse calls.

Live Preview tables create embedded CodeMirror editors whose documents contain individual cells.
Read decoration settings from the owning note's editor, and keep the current-file index attached
to the full-note editor when the caret enters an embedded editor.

`npm run build` writes the distribution to `dist/local-tags/`:

- `main.js`: minified plugin code, including the complete GPL v3 text and applicable third-party notices.
- `manifest.json`: plugin identity, version, and Obsidian compatibility.
- `styles.css`: plugin styles.
- `LICENSE`: the project's GPL v3 terms.
- `THIRD-PARTY-NOTICES.txt`: notices for third-party code retained in the production bundle.

Only `main.js`, `manifest.json`, and `styles.css` are attached to a GitHub release and receive build-provenance attestations. The build retains `LICENSE` and `THIRD-PARTY-NOTICES.txt` as readable copies of the license texts already embedded in `main.js`; they are not separate release attachments.

Additional build-analysis output is for development and is not a runtime installation file. Do not hand-edit generated files. Changes to dependencies require regenerating and checking the applicable notices.

Obsidian's community-plugin installer downloads only `main.js`, `manifest.json`, and `styles.css`; it does not install the separate license attachments. The build therefore embeds the complete `LICENSE` text and third-party license notices in `main.js` as comments. Keep this embedding when changing the build: a license identifier or URL alone does not carry the license text to those installations. See the [Obsidian release and installation process](https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin) and the [GNU explanation of including the license](https://www.gnu.org/licenses/gpl-faq.en.html#WhyMustIInclude).

## Manual verification

1. Build the exact source and settings intended for release.
2. Copy the distribution files to a test vault's `.obsidian/plugins/local-tags/` directory.
3. Open the vault in Obsidian and enable Local Tags; disable and re-enable an already enabled installation after replacing files.
4. Check tag entry, completion, file switching, the tag panel, current-file search, Source mode, Live Preview, Reading View, and appearance settings.
5. Shift+click panel tags to check cycling and highlights in all three modes. Check cursor and selection preservation, hidden Live Preview prefixes, nested lists, and table cells.
6. Confirm that editing or changing the target clears the highlight, and check the plugin's behavior after disabling and re-enabling it.

For [per-note decoration](usage.md#per-note-decoration), also check the following.

- Check parent inheritance, child overrides, empty values, and invalid-value messages in Source mode, Live Preview, Reading View, and the tag panel. Confirm that invalid values inherit while other valid attributes remain active.
- Use **Add missing settings** and **Remove empty settings** to check the six-attribute order, preservation of existing values and empty tag definitions, and unchanged content when an action is repeated.
- Check caret-targeted and whole-note **Random decoration**, the vivid complementary colors, and preservation of emphasis settings and attributes excluded with a leading `.`.
- Check **Sort settings**, **Expand to tag headings** in editing mode, and applying or canceling a color change through an inline swatch.
- Confirm that configuration errors and unsafe comment insertions prevent writes, and that unrelated note content remains intact.

For [tag descriptions](usage.md#tag-descriptions), check completion rows, Enter insertion, note tooltips in all three modes, and panel hover and keyboard focus. Check that click and Shift+click instructions appear above the panel's tag list.

- Confirm exact tag-name and file scoping, separate child descriptions, and plain-text display after comment removal.
- Edit or remove a description and switch files to check that previous descriptions disappear. Check the documented duplicate-definition and configuration-structure behavior.
- Dismiss a tooltip with Esc, scrolling, or a file switch, then disable the plugin and check that the tooltip closes.

Use the same version of the source, settings, and distribution for verification and release. Keep the vault's notes and existing settings when replacing the runtime files.

Once a release is approved for Obsidian's community directory, also check installation or update through Obsidian's community-plugin settings.

For [tag panel search](usage.md#tag-panel-search), check immediate substring filtering in English and Japanese, independent **Tag name** and **Summary** checkboxes, ancestor context, both targets disabled, and clearing the query. Confirm that typing keeps input focus, file switches use the new note's descriptions, description edits update results, and click and Shift+click retain their documented behavior.

## Prepare a release

Record user-visible changes under `[Unreleased]` in `CHANGELOG.md`, which is the source for release notes. When the version is ready, run:

```sh
npm run release:prepare -- 0.1.0
```

Replace `0.1.0` with the intended stable version for subsequent releases. The command updates `package.json`, the lockfile's root package, `manifest.json`, and `versions.json`; it moves the unreleased changelog entries to the version's dated section and leaves an empty `[Unreleased]` section. Release dates use UTC.

The command does not commit, create a tag, push, or publish a release. Review its changes and run the checks before following the approved branch and release process.

## Release draft and publication

1. Use the approved commit for the release; the version tag must match `manifest.json` exactly, such as `0.1.0`.
2. Create and push that tag when authorized.
3. GitHub Actions checks and builds the tagged source, generates build-provenance attestations for `main.js`, `manifest.json`, and `styles.css`, then creates a draft release containing those three files using the corresponding `CHANGELOG.md` section.
4. Review the draft and its three runtime files, including the license texts embedded in `main.js`, then publish it as the maintainer.

Pushing source to the public repository makes that source visible before a draft release is published. A draft is a review step for the distribution, not a way to keep pushed source confidential.

Keep the source at the tag and the attached distribution in agreement. GitHub's source archives identify the tagged source; the repository contains the build configuration and locked dependency information needed to reproduce it. Check the license texts, notices, and source availability along with the distribution.

The release workflow uses `actions/attest` with `id-token: write` and `attestations: write`.
After downloading a release asset, verify its provenance with
`gh attestation verify main.js --repo mstksb/obsidian-local-tags`, replacing `main.js`
with the downloaded file's path. See [GitHub's artifact attestation documentation](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations).
Attestations are generated when the updated release workflow runs. Adding this configuration
does not generate attestations for previously published assets.

Publishing a GitHub release and listing the plugin in Obsidian's community directory are separate steps. Community-directory installation becomes available after the listing is accepted.
