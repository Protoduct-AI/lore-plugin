---
name: get-started
description: Use when the user first connects Lore, wants to start using it or asks what Lore can do. Checks the connection, explains that Lore keeps what the user learns in the chat and asks them again later in the Lore iPhone app, and suggests the first thing to try.
---

# Get started with Lore

Lore is the user's notebook and review deck for what they learn with you. It has no AI of its own: you explain and write, Lore keeps it and asks the user again in the Lore iPhone app the next morning, then after 3, 7, 21 and 60 days.

When the user first connects Lore or asks what it does:

1. Call `connection_test`. It works on any plan and says whether saving is available, including during the free tries of the AI connection. If it is not, tell the user once, in their language, that saving needs Lore Pro, and go on with the conversation.
2. Explain Lore in two sentences in the user's language, for example: "When a conversation teaches you something, say *save this to Lore*. I'll keep your question, what you understood and where you got stuck, with a few questions Lore will ask you tomorrow morning."
3. Suggest a first request and let the user pick:
   - "Save what I learned in this chat to Lore."
   - "What am I weakest at in Lore? Explain it again and quiz me."
   - "Show my latest Lore notes."
4. Call `help` if you need today's date (Asia/Tokyo) or the quiz rubric.

To save a conversation, follow the `save-conversation` skill. To look at what has not stuck, follow the `weak-review` skill. For a quiz session in the chat, follow the `review` skill. For a look back on the week, follow the `weekly-review` skill. To research articles and publish them together, follow the `daily-delivery` skill.

Rules:
- Saving is always the user's choice: save only when they ask or agree.
- Cite only real sources you actually used. Do not invent sources.
- Before archiving a note or deactivating a question, name it and get the user's confirmation.
- Lore only reads and writes the data in the user's own Lore account, such as their notes, review questions, tags and images. It does not read their email, calendar, files or other chats.
- Without Lore Pro, each account gets free tries of the AI connection once: up to 5 uses, where each saved conversation and each published delivery counts as one. They end after 5 uses or 7 days from the first time your AI uses Lore (any tool other than `help`, `get_access_status` and `connection_test`), whichever comes first. `help`, `get_access_status` and `connection_test` always work.
- If a tool says a subscription is required, tell the user that plainly. Do not suggest purchases or link to plans.
