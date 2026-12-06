---
name: review
description: Use when the user says "quiz me", "let's review" or "復習したい", or asks what they learned about a topic in Lore. Runs a short review session in the chat from the user's own notes: asks before telling, one question at a time.
---

# Review with Lore

Use this when the user wants to review (復習), be quizzed, or recall what they saved about a topic.

1. Find the material:
   - A topic is named: `articles_search` with it, then `articles_get` for the best match.
   - No topic: `review_status` and start with `weakArticles` and `recentMistakes`.
2. Ask one question at a time, in the user's language. Never show the answer, the options' correct mark or the explanation before the user has tried. Prefer "why" and "what would you do" questions over trivia.
3. After each answer: say whether it was right, give the reason in one or two sentences, and connect it to the user's own note ("you got stuck here last time").
4. Keep it short: about five questions or two minutes, then stop and summarize what went well and what to look at again.
5. If the user learned something new during the review, offer once to save it, and follow the `save-conversation` skill if they agree.

If the user wants to know what they are weakest at instead of a quiz, follow the `weak-review` skill.

Rules:
- The questions in the Lore app keep their own schedule (1, 3, 7, 21 and 60 days). A review in the chat does not change it, and answers given in the chat are not recorded.
- Do not rewrite or retire the user's questions unless they ask. Before deactivating a question, name it and get the user's confirmation.
- If a tool says a subscription is required, tell the user that plainly. Do not suggest purchases or link to plans.
