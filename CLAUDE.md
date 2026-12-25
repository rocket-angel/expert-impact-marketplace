# Adding a skill to this marketplace

The list is `.claude-plugin/marketplace.json`. To add a skill:

1. Its repository needs `.claude-plugin/plugin.json` with a name and a description. Without it, add that file there first.
2. Add one item to `plugins`, with the same name as in that `plugin.json` and the repository's `https://...git` address.
3. Add its row to the table in `README.md`.
4. Run `claude plugin validate .`, then install the new item once in an empty configuration folder
   (`CLAUDE_CONFIG_DIR`) to see that it works.
5. A private repository cannot be installed by people without access to it: say so before listing one.
6. Commit and push only when the owner says so.
