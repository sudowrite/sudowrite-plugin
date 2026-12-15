# Sudowrite

Plan a novel or story with Claude and keep the plan in your Sudowrite account: the premise, characters, world, the decisions you make and a chapter outline. Open the story in Sudowrite when you're ready to write.

## How to use

Add the plugin, connect Sudowrite when Claude asks, then try:

- "I have an idea for a novel about a lighthouse keeper who gets letters dated fifty years from now. Help me develop it in Sudowrite."
- "I want to write a cozy mystery but I don't have an idea yet. Help me find one and keep it in Sudowrite."
- "What have I decided so far in The Salt Road, and what's still open?"
- "The plan feels ready. Build a chapter outline."

## What's in this plugin

- **The Sudowrite connector.** It connects Claude to Sudowrite's server at `https://mcp.sudowrite.com/mcp`, which Sudowrite runs.
- **One skill, `story-brainstorm`.** It tells Claude how to develop a story with you: ask before suggesting, offer three to five options that differ, ask one question at a time, save each decision as you make it, and ask before building an outline.

The plugin has no scripts, hooks or commands. It runs nothing on your computer, reads no local files and contacts no server other than Sudowrite's.

## What you can do

- Start a story from an idea, or find one.
- Ask for options when you're stuck, and for character names from name records for the United States, England and Wales, France and Regency England.
- Have Sudowrite's Story Engine build a chapter outline, then add, rename, move or cut acts and chapters.
- See the plan or the outline on a card, and open the story in Sudowrite.
- Pick the story up in a later chat.

Stories you started in Sudowrite can be read but not changed. The plugin is for planning. It doesn't write or edit your manuscript.

## What it sends and saves

- When Claude uses a Sudowrite tool, what that tool needs goes to Sudowrite: for example the premise, a character's details, or a decision and the words you used to make it.
- Sudowrite saves these to your account as a project with a Story Bible and an outline. Each decision is saved as settled, leaning, open or turned down.
- To suggest ideas and build outlines, Sudowrite sends the story plan to the AI model providers it uses. Name suggestions come from public name records and use no AI model.
- For quality review and troubleshooting, Sudowrite keeps a record of each tool call, with what Claude sent and what it got back, and sends that record and records of selected model calls to Raindrop. These can include your writing, prompts and generated text, associated with your account, connected assistant and story. A conversation identifier is included when the assistant supplies one; the integration does not automatically import your entire assistant conversation.
- Separate usage events, such as connecting, saving a plan and opening a story, contain identifiers, counts and categories rather than story text. Sudowrite processes them through analytics services including Mixpanel and Customer.io.
- To request deletion of your Sudowrite data, email hi@sudowrite.com. Disconnecting an assistant does not delete that data.
- Privacy policy: https://www.sudowrite.com/privacy-policy

## Credits

Sudowrite's brainstorming and outline building use credits; reading and saving your plan, editing the outline and name suggestions don't. With a paid Sudowrite subscription they use credits from your Sudowrite balance, as in Sudowrite, and an outline only once it's saved; Claude tells you before the first time. Without one, you get a daily allowance. When there isn't enough left for a request, nothing is changed and Claude tells you what you can still do.

## Signing in and disconnecting

The first time Claude uses Sudowrite, it opens Sudowrite's Connect page. Sign in, or create an account, and select Allow. The page lists what Claude will be able to do: read your Story Bibles and outlines, and start new stories and save their Story Bible and outline.

To disconnect, open Connected assistants in Sudowrite (https://editor.sudowrite.com/pages/connections) and select Disconnect. It signs Claude out right away.

## Saving without confirming each time

Whether Claude asks before a save depends on your settings. To stop the prompts, choose "Always allow" when Claude asks to use Sudowrite, or set Sudowrite's tools to "Always allow" under Customize › Connectors.

## Requirements

A Sudowrite account.

## Support

hi@sudowrite.com

## License

MIT. The Sudowrite name and logo are not covered by this license.
