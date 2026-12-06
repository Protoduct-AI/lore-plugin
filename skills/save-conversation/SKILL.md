---
name: save-conversation
description: Use when the user says "save this", "remember this" or "Lore に残して", or agrees when you offer to save what they learned in this conversation. Writes their own question, what they understood and where they got stuck, plus 1 to 3 review questions, in one call.
---

# Save this conversation to Lore

Use this when the user asks to save, keep or remember what they learned in this chat (e.g. "save this to Lore", "Lore に残して", "覚えておきたい"), or says yes when you offer at the end of a real learning conversation. Offer at most once; never save without the user asking or agreeing.

Call `conversation_save` once. It is the only tool for this: do not use `articles_upsert` or a delivery.

Write from the user's side, in the user's language. What matters is their own learning, not a general explanation they could ask for again.

- `firstQuestion`: the user's first question in this conversation, in their own words.
- `title`: short, about the topic (not "Conversation summary").
- `summary`: the gist in one sentence.
- `bodyMarkdown`: short sections with headings in the user's language:
  - What I understood (up to 3 points)
  - Where I got stuck: what they asked again, misunderstood or found surprising. This is the most important part.
  - Still unclear: what to ask next time.
  Do not start with an H1 that repeats the title, and do not add a sources section.
- `sources`: only real https pages you actually used in this conversation. Leave it empty when everything came from the chat. Never invent a source or a link.
- `quizzes`: 1 to 3 questions following the rubric (call `help` if you need it). At least one must be about where the user got stuck. Japanese: question within 60 characters, options within 25; ○/× for true/false. Other languages: 120 and 60; True/False.
- `externalId`: unique across the account, e.g. `2026-11-10-vaccine-fever`; questions `…-q1`, `…-q2`. Reuse the same ids only to retry or update the same note.

After it succeeds, tell the user in one line: saved, how many questions, first review tomorrow morning. If it returns an error with `field` and `fix`, fix that field and call again.

Rules:
- Save once per conversation topic. To change a note you saved, call `conversation_save` again with the same `externalId` instead of creating a second note.
- Lore only reads and writes the data in the user's own Lore account, such as their notes, review questions, tags and images.
- If a tool says a subscription is required, tell the user that plainly, once, and keep the conversation going: their chat is not lost. Do not suggest purchases or link to plans.
