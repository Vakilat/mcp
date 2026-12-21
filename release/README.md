# Releasing the Claude and ChatGPT plugins

`release/listing.json` is the one source for both plugins: the version, the names, the Claude
one-liner and description, the ChatGPT short and long descriptions, the starter prompts, the
release notes, the tool list, the ChatGPT review cases and the ChatGPT README section. The
skill, the README, the licence and the icon are shared files at the repository root.

| Built from the source             | Where it goes                                             |
| --------------------------------- | --------------------------------------------------------- |
| `.claude-plugin/plugin.json`      | Committed; the Claude directory reads it                  |
| `.claude-plugin/marketplace.json` | Committed; `/plugin install vakilat --marketplace` reads it |
| `vakilat-chatgpt-<version>.zip`   | Release asset; uploaded by hand to the ChatGPT portal     |
| `listing-texts.md`                | Release asset; the texts to paste into either portal      |

## Routine

1. Change `release/listing.json` (always a new `version`), and the skill or README if needed.
2. Rebuild the Claude manifests:
   `awk "/<<'NODE'\$/{f=1;next} /^ *NODE\$/{f=0} f" .github/actions/claude-plugin/action.yml | sed 's/^        //' | MODE=write node --input-type=module -`
3. Open a pull request. **Plugin checks** must pass.
4. Merge to `main` only when no Claude directory review or appeal is open: every commit on
   `main` is a new directory version and closes an open appeal.
5. Tag the merged commit `v<version>` and push the tag. **Plugin release** drafts a GitHub
   release holding the ChatGPT zip, the listing texts and their SHA-256 sums.
6. Upload the zip at platform.openai.com/plugins and submit it for review.

## What the checks refuse

- Claude manifests that differ from the source, or a tag that differs from the version.
- Plugin files changed without a new version, or a changed name, displayName or author (the
  live Claude listing must be renamed in the directory first).
- A file type the Claude directory refused before (only Markdown, text, JSON, YAML and PNG,
  JPEG, GIF or WebP images), or ChatGPT's `plugin.json`, `mcp.json` or `assets/` at the root.
- A tool missing from the README table, the README counts or the skill.
- A README line the ChatGPT copy drops or changes, other than lines naming prices or plans.
- Prices, plans, subscriptions, upgrades, trials, discounts or promotions in any text ChatGPT
  shows, and any field over OpenAI's documented limits.
