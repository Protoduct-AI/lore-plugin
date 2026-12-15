# Lore plugin

Connects your agent to [Lore](https://lore.protoductai.com), a notebook and review deck app for iPhone, through Lore's hosted MCP server at `https://mcp.lore.protoductai.com/mcp`.

This plugin works in Cursor and Grok Bot. It contains one MCP server and six skills (`get-started`, `save-conversation`, `weak-review`, `review`, `weekly-review`, `daily-delivery`). It has no commands, hooks or local code.

## Requirements

- A Lore account (the one you use in the Lore iPhone app).
- Lore Pro for ongoing use. Without Pro, each Lore account gets free tries of the AI connection once: up to 5 uses, where saving a conversation (`conversation_save`) and publishing a delivery (`deliveries_commit`) each count as one. While they last, the other tools work too.
- The free tries end after 5 uses or 7 days from the first time your AI uses Lore (any tool other than `help`, `get_access_status` and `connection_test`), whichever comes first, and do not start again. After that, `help`, `get_access_status` and `connection_test` still work, and every other tool returns a short message saying a subscription is required.

## Connect

1. Install the plugin from the marketplace.
2. When the agent first calls Lore, a sign-in page opens. Sign in with your Lore account and approve access. Lore uses OAuth 2.1 with PKCE and dynamic client registration, so there is no API key to paste.
3. To disconnect, remove the plugin.

## Try it

- "Save what I learned in this chat to Lore."
- "What am I weakest at in Lore? Explain it again and quiz me."
- "Show my latest Lore notes."

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `help` | Explain what Lore can do and whether the tools are usable now | No |
| `get_access_status` | Check your subscription status | No |
| `connection_test` | Confirm the connection and record the time in the app | Yes |
| `conversation_save` | Save what you learned in a conversation as one note with 1 to 3 review questions | Yes |
| `articles_list` | List your articles | No |
| `articles_get` | Open one article | No |
| `articles_search` | Search your published articles | No |
| `articles_upsert` | Create or update one article with cited sources | Yes |
| `articles_archive` | Archive an article, or restore it | Yes |
| `quizzes_list` | List your quiz questions | No |
| `quizzes_upsert` | Add or replace one multiple-choice question for an article | Yes |
| `quizzes_deactivate` | Stop using an outdated question, keeping its answer history | Yes |
| `tags_list` | List your tags | No |
| `tags_upsert` | Create or rename a tag | Yes |
| `assets_upload` | Store one image for an article | Yes |
| `deliveries_prepare` | Start today's delivery of articles | Yes |
| `deliveries_commit` | Publish the delivery to your iPhone and send one notification | Yes |
| `review_status` | Read recent quiz answers and the topics you miss most | No |

## Privacy

Lore only reads and writes the data in your own Lore account, such as your notes, review questions, tags and images. If you add an image by its web address, Lore downloads that one image to save it. It does not read your email, calendar, files or other chats, and it cannot message anyone. Publishing a delivery may send one private notification to your own iPhone.

- Privacy policy: https://mcp.lore.protoductai.com/privacy
- Terms: https://mcp.lore.protoductai.com/terms
- Support: https://mcp.lore.protoductai.com/support (support@protoductai.com)

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository, not the Lore service.
