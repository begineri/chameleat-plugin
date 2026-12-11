# Chameleat

Recipes only from what you own.

Chameleat keeps a list of the food in your kitchen, and Claude uses it to suggest and save recipes you can actually cook. You photograph what you buy or just say what you bought, Claude saves the items it reads (a tap takes one back), and later you ask what to cook. Recipes are for one person by default (more when you say how many) and use only the food, everyday seasonings and cookware you have recorded.

The cards are shown in English or in Simplified Chinese, following the language you choose for your kitchen when you sign in (other languages show English for now). Claude answers in your language.

## What is in this plugin

- **Skills** that tell Claude when to use Chameleat and in what order: check the kitchen first, save the food you photograph or say you bought and show it on a card, mark food as used up, write and save a recipe.
- **A connector** (`.mcp.json`) pointing at the Chameleat server, `https://chameleat.page/mcp`. It is the same server as the Chameleat connector in the directory, so you see one set of tools.

## Set up

1. Add the plugin, then open its **Connectors** tab, select **Add**, then **Connect**.
2. Sign in on the Chameleat sign-in page with your Google account.
3. Optional, to save photos you send in a chat: in Claude's **Settings › Capabilities**, keep **Create and edit files** and **Use the internet while making files** on, and add `chameleat.page` to **Allowed websites**. Without this, items are still saved, but without their photos.

Set it up on claude.ai or the desktop app first. On a phone, Chameleat works in the Claude app once it is set up on your account.

## How to use it

- **Log groceries:** send photos of what you bought, with or without text, or just say what you bought. There is nothing to switch on: Claude saves the items straight away and shows a card with one row per item; tap a row within the hour to take it back. Food you only mention in passing, or that is not in your kitchen (a meal out, a friend's shopping), is not recorded.
- **Used up:** say "the eggs are used up". The item is marked used up and a small card shows it. If that was a mistake, say so and Claude marks it available again.
- **Cook:** ask "what can I cook tonight?" Claude answers from what you have and says what is missing. Say "save the second one" or "give me a recipe" to save a recipe. You can also paste a recipe; Claude rewrites it for the number of people you ask for (one by default) with what you have, and says what it changed.
- **Cookware and seasonings:** tell Claude which pans and appliances you have, or tick them on the card Claude shows.
- **What is at home:** ask "what is at home?" for the list of your food, "what recipes did I save?" for your recipes, or "what cookware do I have?" to see and tick your cookware and seasonings. Each answer is a card in the chat.

## What the tools can change

What Chameleat's tools can change: they add, change and delete the food items, recipes and photos in your own Chameleat kitchen, and nothing else. delete_items deletes food items and recipes (they can be restored for 30 days); remove_food_photo deletes a photo from a food item; correct_food and split_food change or split a saved food item; mark_foods_used_up and set_cookware change what is marked as at home. send_feedback sends your own words to the Chameleat developer, only when you ask it to. Nothing is published, paid for or shared with anyone else.

## What data is sent, and where

Everything goes to one place: the Chameleat server at `chameleat.page`, the same server as the connector. The plugin sends nothing to any other service.

- Through the connector's tools: food items Claude read from your photos or messages (names, short notes, dates), recipes Claude wrote, the cookware and seasonings you have, and which items are used up.
- Photos you send in a chat: when Chameleat records food from them, the skill asks Claude to upload those photos from Claude's file-creation environment to the same server, using a one-time ticket from the `prepare_photo_upload` tool. This only works if you added the server's domain to Allowed websites (see Set up). Camera metadata such as GPS location is removed before a photo is stored.
- Sign-in: your account identifier, and your email address from Google when you sign in with Google.
- For each tool call we log which tool ran, when, and whether it worked. We do not store your conversations.
- Feedback you ask Claude to send us (to report a problem or suggest something): your words, when, the skill version and which tools ran just before. Kept 90 days; no photos.

The server does not call any AI service. Claude, under your own Claude plan, reads your photos and writes your items and recipes.

Data is kept by Cloudflare: account and kitchen records in a database in Western Europe, photos in Cloudflare's global key-value store. Unused uploads are deleted after 24 hours, unconfirmed items after 7 days, tool logs after 30 days, feedback after 90 days. Your food, recipes and photos stay until you delete them or your account. Details: https://chameleat.page/privacy

## Delete your data

Delete single items or recipes by asking Claude to. To delete your account and everything in it: https://chameleat.page/account, or email chameleat.plugin@gmail.com.

## Support

chameleat.plugin@gmail.com · https://chameleat.page/support

## License

Copyright begineri. All rights reserved. See `LICENSE`.
