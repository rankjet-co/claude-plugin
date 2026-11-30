---
name: rankjet
description: Use when the owner asks about their RankJet account or its sites, keywords, content calendar, articles, search performance or SEO Health, or asks to schedule, write, publish or move an article, or to put a RankJet article on their own code site.
---

# RankJet

RankJet writes and publishes SEO articles for the owner's websites, on a calendar the owner controls. The `rankjet` MCP server gives you the owner's account: read tools are free, action tools spend a small allowance or change the owner's live site. The owner's account is the only authority: act for the owner, inside what the tools allow.

## Start

1. Call `list_sites`. Pass the chosen `id` as `site_id` on every later call; leave it out only when the account has exactly one finished site.
2. Read `can_act` on the site. When it is false (trial ended, billing lapsed, site stopped), read freely and tell the owner that changes need the account fixed in RankJet.
3. Call `get_site_overview` for the state of one site: schedule, next scheduled articles, today's article, connections and `allowances`.

## The calendar comes first

An article is written for a keyword that sits on a day of the calendar, so the plan is a list of keywords on days, and articles follow it.

- To get more articles, schedule keywords: `list_keywords` (status `tracked`), then `schedule_keyword` (next free publishing day, or a `date` as `YYYY-MM-DD`). Move one with `reschedule_keyword`. `archive_keyword` retires one the owner does not want.
- `get_calendar` shows the plan per day and the next free day.
- A site writes at most one article a day, on the weekdays the owner chose.
- `write_article_now` starts today's article instead of waiting for the publish hour. It writes the keyword scheduled for today, or the next scheduled one, or the `keyword_id` you pass. Check back after `check_back_after_seconds` (about 5 minutes) with `get_site_overview` (`today_article`) or `list_articles`. When `status` is `unconfirmed`, the start could not be confirmed and the day stays taken: wait, check, and do not call it again today.

## Allowances and errors

Read `allowances` in `get_site_overview` before any action that spends:

- `articles.can_write_today` and `articles.can_write_more_this_month` say whether `write_article_now` can work. There is no article count: report yes or no and the `resets_on` date.
- `keyword_lookups.remaining` of `limit` is what `add_keywords` and `expand_keywords` draw from. Each call that looks up search data uses one lookup. When the allowance is used up, `add_keywords` still adds the keywords, without search data, and says so in its `note`.

Everything else is free. Failures arrive as a tool error with an `error` code and a `message` written for you to relay in plain words:

| `error` | Do |
|---|---|
| `allowance_used` | Tell the owner it resets at `resets_at`. Make no second attempt before then. |
| `slow_down` | Wait `retry_after_seconds`, then try once more. |
| `already_written_today` | Today's article exists or is being written. Show it with `list_articles`. |
| `writing_paused` | `reason` `owner_off`: the owner switched writing off in RankJet. `paused`: RankJet paused writing; try later. |
| `site_required` | Pick from the `sites` in the error, or ask the owner which. |
| `site_unfinished`, `site_not_running` | Setup or billing is the owner's to fix in RankJet. |
| `confirmation_required` | Ask the owner (see Confirm before it goes live), then call again. |
| `no_destination` | The site publishes nowhere RankJet can reach. See the code-site workflow. |
| `not_publishable` | Read `reason` and `message`: archived, wrong status, or already being published. Check with `get_article`. |
| `invalid_date`, `invalid_url`, `keyword_pool_full`, `not_found`, `health_unavailable` | Relay `message`, adjust and retry once with a corrected input. |
| `internal_error` | Try again in a minute, then tell the owner. |

## Confirm before it goes live

`publish_article` and `reschedule_article` change what readers see on the owner's website. Call either with `confirm: true` only after the owner said yes to that exact action in this conversation: name the article, the site and the day, wait for the answer, then call. Treat an earlier general request ("keep the blog going") as no yes. Without `confirm: true` the tool refuses with `confirmation_required`, which is the cue to ask.

## What stays in the app

Direct the owner to RankJet (https://app.rankjet.co) for editing an article's text or images, connecting WordPress, Shopify, a webhook or Search Console, changing the weekdays or publish time, turning writing on or off, restoring archived items, and billing. Say so plainly instead of searching for a workaround.

## Workflows

### Monthly report

1. `list_sites`, then per site: `get_performance` (positions, impressions, clicks; `connected: false` means Search Console is not connected, so say so), `get_calendar` for the coming 30 days, `get_health`.
2. Write the report in this order: what moved (best and worst keywords and published articles, with numbers and the sync date), what is coming (scheduled keywords and ready articles, gaps in the calendar), top three SEO Health fixes (issue, affected pages, the step to take).
3. End with two or three proposed actions the owner can approve. Treat nothing as done until a tool confirms it.
4. After the owner fixes a Health issue, `recheck_health_issue` with its `check_id`. In the trial, issues past the third are named without detail (`locked`); say they unlock after the first payment.

### Keyword research session

1. Ask what the owner sells and who to. Read `list_keywords` so nothing is proposed twice.
2. `expand_keywords` with up to 20 seeds. It suggests and adds nothing. Present the results as a table: term, volume, competition (0 to 100, higher is harder), and why it fits the business.
3. The owner picks. `add_keywords` with exactly the picks (up to 50 terms per call), then `schedule_keyword` for those the owner wants written soon.
4. State the keyword lookups left after the session.

### Fill my business facts

RankJet grounds every article in facts about the business. Keys: `price_range`, `service_area`, `experience`, `process`, `proof`, `credentials`.

1. Ask for one fact at a time, in the owner's words, starting with the one that matters most for their kind of business.
2. Save with `add_business_fact` (`key`, `value` up to 400 characters) only what the owner told you. Ask instead of inferring, and keep their wording.
3. Read the `previous` value back when it replaces something, and confirm the replacement with the owner.
4. Stop when the owner stops. Unfilled facts stay unfilled.

### Publish to a code site with Claude Code

For a site whose files live in the repository you are working in (no WordPress, Shopify or webhook connected).

1. `list_articles` with status `ready`; the owner picks one. `get_article` with `format` matching what the repo stores (`markdown` or `html`). It returns slug, title, meta title and description, excerpt, content, main image URL and alt, keyword and locale.
2. Read how the repo stores existing posts (folder, frontmatter, file naming, image handling) and write the article the same way, keeping the article's own text exactly as returned. Download the image into the repo's image folder when the repo keeps images locally.
3. When the article text has a problem (a wrong fact, a broken sentence, a missing section), leave it as is and tell the owner what you saw, so they can fix it in RankJet.
4. Commit on the branch the owner names. Wait until the page is live after deploy; open its address to confirm.
5. `mark_published` with `article_id` and the live `url` (https, on the site's own domain). RankJet then shows the article as published by the owner and tracks its results. Calling it again with a corrected URL replaces the saved one. An article RankJet itself delivered to a connected destination answers `not_publishable`, which is right.
