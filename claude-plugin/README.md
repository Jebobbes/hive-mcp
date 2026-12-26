# Hive

Official Hive plugin, maintained by Yoav through the `Jebobbes` GitHub account. This package contains connector configuration and agent guidance. Hive's application source and credentials are not included.

- Product: https://hivepublish.com
- Documentation and support: https://hivepublish.com/developers
- Privacy: https://hivepublish.com/privacy
- Terms: https://hivepublish.com/terms
- Publisher contact: yoav@hivepublish.com
- Support: support@hivepublish.com
- MCP endpoint: https://hivepublish.com/api/mcp

## Connect from Claude

Install the Hive plugin or add its separately listed MCP connector. Enable Hive's MCP server, sign in to Hive and select your workspace. Review and approve the requesting client's permissions. Both use the same hosted endpoint. The plugin adds the guidance in `skills/hive/SKILL.md`; the connector exposes the permitted live tools.

For Claude Code, `.claude-plugin/plugin.json` declares `./.mcp.json` and `./skills/`. The remote MCP configuration uses HTTP and contains no authorization header, credential, local command or startup script. Hive's protected OAuth connection handles sign-in. Existing connections need reconnection only when the person chooses to grant newly requested permissions. Refresh tool discovery after reconnection or a permission change. An empty workspace cannot supply historical social-account metrics.

## Examples to try

- "Show me which posts did best on my Instagram this month, and what they have in common."
- "Write a post about our new class, show it to me, and schedule it for Tuesday at 18:00 after I approve."
- "When someone comments PRICE on my latest reel, send them the link in a private message. Prepare it and show me before it goes live."
- "Add a button to my Hive Bio page that opens our booking page."

## If something does not work

- **No tools appear, or Hive asks you to sign in again:** open the Hive connector in Claude, connect again and sign in to Hive.
- **Claude sees no social accounts:** connect a social account in Hive first, at https://hivepublish.com.
- **Hive says a permission is missing:** connect again and tick that permission, or ask your workspace owner.
- **An action asks for approval:** open the Hive link it returns, check the action and approve it there.
- **Still stuck:** write to support@hivepublish.com.

## Current capabilities

Start with `read_product_knowledge` and the live connection's tool list. Discover additional controls with `list_workspace_operations` and use only the operations and arguments it returns. Access depends on the connection's scopes, workspace role, plan, account access and each operation's readiness checks. No fixed tool count or plugin version proves every Hive screen, provider account or database prerequisite is ready.

Available controls include DM automations (Honeycomb), Hive Bio, supported Inbox and workspace operations, content planning and publishing, and analytics. Media upload may require the client's file-transfer support or Hive's native uploader. Provider sign-in, credentials, card entry, passwords and security challenges stay in protected browser steps. Missing provider data stays missing; fixtures must not be presented as real activity.

Writes are marked for confirmation in the AI client. Hive adds exact-action approval when the connection's policy requires it, and administration always requires separate Hive approval. The AI cannot approve itself. Private text stays masked by default. A workspace owner or admin must enable both external-AI access and private-body sharing in Inbox privacy settings. Explicit requests for original Inbox text use only the permitted native reveal controls, with the connection's scopes, role checks, confirmation and access audit. Permitted private exports can also contain original information and follow their own scope, access, consent and audit requirements. Do not repeat an action to recover a large result or after an uncertain delivery warning.

For current pricing, trial terms and plan-specific capabilities, read Hive's product information tools or https://hivepublish.com/ai-info. This plugin does not embed a price or network count that can become stale.

## Other AI models that write results

Some Hive actions send your request to another AI model, and that model writes the answer, not the assistant you are chatting with. These companies run the models:

- **Anthropic (Claude)** and **Google (Gemini)** write suggested replies, test replies, automation drafts, automation AI replies, captions and ideas. In Short Form Studio, Anthropic's Claude picks the clips and writes their short texts.
- **ElevenLabs** turns a video's speech into text for subtitles in Short Form Studio, with Google as the backup.

If your workspace has connected its own AI provider and you choose it, that provider receives the request and writes the answer instead. The text needed for the action, which can include messages from people who contacted you, is sent to the company that runs the model. Details: https://hivepublish.com/privacy

## Branding and updates

The Hive bee is the official Hive mark. Anthropic's directory keeps its own reviewed listing metadata. This package does not claim it can approve pending directory edits.

The hosted MCP server, plugin package and directory listing have independent versions and approval histories. Deploying Hive does not publish a new plugin package, approve directory metadata, update every installed copy or expand a saved OAuth grant. Anthropic follows the existing submission's tracked branch or tag and scans new commits. A GitHub push webhook can accelerate that scan, but scheduled checks also exist. No build or polling job is needed in this package.

## Reviewer access

See `REVIEW.md`. Dedicated reviewer credentials must use the marketplace's secure review channel. They are never included in a public repository. Reviewer access is ready only after a real login, workspace selection, OAuth completion, permitted tool discovery and a permitted read succeed. A passing local package check is not proof of reviewer access or directory approval.

`TOOL_LEDGER.md`, when present in the source repository, is a historical September test record. It does not establish today's tool count, first-attempt connection behavior or full provider coverage.

## License

MIT. The Hive bee identifies Hive and is not permission to present another product as Hive.
