# Chameleat

Recipes only from what you own.

Chameleat (chameleat) is a personal kitchen inventory for one person. Send a photo of your groceries, or say what you
bought or used up, and it keeps a list of your foods, seasonings and cookware. Ask what to cook tonight and it writes
recipes (one serving unless you ask for more) that use only what you already have, and saves the ones you keep.

## What is in this plugin

- One skill (`skills/kitchen-record/SKILL.md`) that tells the model when to use the kitchen tools and which one to call first.
- The address of our MCP server: `https://chameleat.page/mcp`. The plugin contains no keys or secrets.
- No hooks, commands or agents.

## How to use it

Install the plugin, then connect "chameleat". You sign in on our own page. After that, send a food photo, say "I bought a bag of oranges", or ask "what can I cook tonight?".

## What data goes where

- Everything the tools receive goes to our server at `https://chameleat.page`, which runs on Cloudflare: the foods, cookware and
  recipes the model writes from your messages, and which foods you mark as used up. The server stores them in your
  account so the cards can show them. It does not call any other AI service.
- Photos you send in the chat: when the model can run code, the skill has it upload those photos to the same server, so they appear on the cards. Otherwise the photos stay in the chat and only the text is saved.
- Nothing is sent to any other address. Privacy policy: https://chameleat.page/privacy

## Support

chameleat.plugin@gmail.com · https://chameleat.page/support

## License

Copyright begineri. All rights reserved. See LICENSE.
