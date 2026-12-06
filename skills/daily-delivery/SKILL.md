---
name: daily-delivery
description: Use when the user asks for researched articles in Lore, a daily delivery (毎朝の配信), or a topic to be researched and delivered with quizzes. Checks what the user has not retained and what already exists, writes the articles and three questions each, then publishes once. Not for saving the current conversation.
---

# Deliver a day's articles to Lore

A delivery is one batch of researched articles for one day. Its articles stay drafts until the delivery is published; publishing shows them in the Lore app and sends one notification to the user's iPhone. To keep what the user learned in this conversation, follow the `save-conversation` skill instead.

## Steps

1. Call `help` for today's date (Asia/Tokyo). Never guess a date.
2. Call `review_status`. `weakArticles` lists the notes the user retains least (lowest `retention` first), `recentMistakes` lists the questions they got wrong, and it also shows a delivery that is still open.
3. Call `articles_search` for each topic you plan to write, so you do not repeat an article that exists. Call `tags_list` and reuse the tag names it returns.
4. If the user gave no topics, propose two or three and let them choose. Where it fits, include one that comes back to a weak note from a new angle.
5. Call `deliveries_prepare` with a title and an `externalId` you can repeat for that day. It returns the delivery's `batchId`. Leave `editionDate` out to use today.
6. For each article, call `articles_upsert` with that `batchId` and its own `externalId`. Write `bodyMarkdown` in the user's language, without an H1 that repeats the title and without a sources section: list every page you actually read in `sources`. Use the type `news` for dated events, with the date the facts hold for in `informationAsOf`; use `learning` for everything else.
7. For an image, call `assets_upload` first. Write `![alt](asset:ID)` in the text and list the same id in `assetIds`, or use it as `coverAssetId`.
8. For each article, call `quizzes_upsert` three times: one question on what the article claims, one on the reason or mechanism, one on what it means in the reader's own day. Follow the rubric that `help` returns.
9. Tell the user which articles are ready. When they want them published, call `deliveries_commit` once with the delivery's `batchId`.
10. Tell the user how many articles and questions were delivered, with the titles.

## Rules

- Cite at least one real source in every article, and only sources you read. Never invent a fact, a date, a source or a link.
- To retry after an error, repeat the call with the same `externalId`. A new `externalId` creates a second copy. If a tool returns an error with `field` and `fix`, fix that field and call again.
- Call `deliveries_commit` once per delivery, after every article and question is saved, and only when the user wants it published. Do not publish a delivery the user has not seen described.
- A delivery holds 1 to 50 articles; one to three is a normal day. A published delivery takes no more articles: open a new one with a new `externalId`.
- To change an article that exists, read it with `articles_get` and pass its revision as `expectedRevision` to `articles_upsert`. Save its questions again after you change its text.
- If a tool says a subscription is required, tell the user that plainly. Do not suggest purchases or link to plans.
