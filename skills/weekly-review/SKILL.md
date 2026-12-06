---
name: weekly-review
description: Use when the user asks for a weekly review in Lore, says "今週の振り返り" or asks what they learned this week. Recall first, then the connections between the week's notes, then what to ask next week.
---

# Weekly review with Lore

Use this when the user asks to look back on their week of learning.

1. Call `help` to get today's date (Asia/Tokyo), then `articles_list` (and `articles_search` with dates or topics if needed) for the notes of the last 7 days, and `review_status` for how review went.
2. Recall first: ask the user two or three questions about this week's notes before showing any summary. Wait for each answer. Focus on the notes with low `retention` and on `recentMistakes`.
3. Then, in the user's language and briefly:
   - how this week's topics connect to each other or to earlier notes,
   - the one or two points that have not stuck yet, re-explained from a new angle,
   - two or three questions worth asking next week.
4. Offer once to save the review: the connections and the still-unclear points in the body, and 1 to 3 questions about the weak points. Follow the `save-conversation` skill, and save only if the user agrees.

Keep the whole review short. Recalling beats rereading: ask more than you tell.

Rules:
- Take the dates from `help`. Never guess today's date or the week.
- Answers given in the chat are not recorded: the review itself happens in the Lore app, on its own schedule.
- If a tool says a subscription is required, tell the user that plainly. Do not suggest purchases or link to plans.
