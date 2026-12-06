# Chameleat

Recipes only from what you own.

This repository is the public package of the Chameleat plugin: the plugin manifest, the skill text that tells the
assistant when to use the kitchen tools, and the address of the Chameleat server. The server itself is not in this
repository. It holds no keys or secrets.

## Add it to Claude

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add begineri/chameleat-plugin
/plugin install chameleat@chameleat-plugin
```

On claude.ai and the desktop app, install Chameleat from the plugin directory.

## What is in it

- `plugins/claude/chameleat/` is the plugin for Claude. Its README says what the plugin sends and where.
- `plugins/openai/chameleat/` is the same plugin in the portable format that other clients read.
- `.claude-plugin/marketplace.json` and `.agents/plugins/marketplace.json` list them.

## License

Copyright begineri. All rights reserved. See `LICENSE`.
