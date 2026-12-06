---
name: weak-review
description: Use when the user asks what they are weakest at in Lore, what they keep getting wrong, why they keep missing something or how their review is going (苦手・復習の様子). Reads the review status, explains the missed point again from the user's own note and from a new angle, and checks it with one question.
---

# Weak spots in Lore

This reads the user's review results and explains them. It changes nothing unless the user asks for a change.

## Steps

1. Call `review_status`. Read:
   - `weakArticles`: notes with a low `retention` (0 = not reviewed yet, 1 = due again tomorrow, 5 = remembered over weeks).
   - `recentMistakes`: the question, the answer the user chose and the correct answer.
   - `today` and `tomorrowDue`: how much review is left today and how much comes tomorrow.

   If nothing has been answered yet, say so, suggest saving a conversation first, and stop here.
2. Tell the user, in their language and briefly, which one or two topics are weakest and the pattern behind the mistakes (for example, mixing up two ideas).
3. Call `articles_get` for the weakest note. Explain the missed point again from a different angle than the note: an example from daily life, a contrast, or a picture in words. Say why the answer they chose is tempting and why it is wrong.
4. Check with one question and wait for the answer before you explain.
5. Offer once to save the new explanation, with one question from where they got stuck, and follow the `save-conversation` skill if they agree. Do not add it to a daily delivery.

For a longer quiz session, follow the `review` skill.

## Rules

- Report the results as they are. Do not grade the user or guess why they missed a question beyond what the answers show.
- Start from the user's own note. If the note does not cover the point, say so before you add to it.
- Answers given in the chat are not recorded: the review itself happens in the Lore app, on its own schedule.
- Before deactivating a question with `quizzes_deactivate` or archiving a note with `articles_archive`, name it and get the user's confirmation.
- If a tool says a subscription is required, tell the user that plainly. Do not suggest purchases or link to plans.
