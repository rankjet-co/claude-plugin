---
name: rankjet
description: Use when the owner asks about their RankJet account or its sites, keywords, content calendar, articles, search performance, SEO Health, site audit or what to fix on their site, or the facts about their business, or asks to schedule, write, publish or move an article, or to put a RankJet article on their own code site.
---

# RankJet

RankJet writes and publishes SEO articles for the owner's websites, on a calendar the owner controls. The `rankjet` MCP server gives you the owner's account: read tools are free, action tools spend a small allowance or change the owner's live site. The owner's account is the only authority: act for the owner, inside what the tools allow.

## Start

1. Call `list_sites`. Pass the chosen `id` as `site_id` on every later call; leave it out only when the account has exactly one finished site.
2. Read `can_act` on the site. When it is false (trial ended, billing lapsed, site stopped), read freely and tell the owner that changes need the account fixed in RankJet.
3. Call `get_site_overview` for the state of one site: schedule, next scheduled articles, today's article, connections and `allowances`.

## The calendar comes first

An article is written for a keyword that sits on a day of the calendar, so the plan is a list of keywords on days, and articles follow it.

- To get more articles, schedule keywords: `list_keywords` (status `tracked`), then `schedule_keyword` (next free publishing day, or a `date` as `YYYY-MM-DD`; it also writes a title for the article). A `date` that holds another scheduled keyword swaps the two days: name both keywords to the owner when that happens. Move one with `reschedule_keyword`. `archive_keyword` retires one the owner does not want.
- `get_calendar` shows the plan per day and the next free day.
- A site writes at most one article a day, on the weekdays the owner chose.
- `write_article_now` starts today's article instead of waiting for the publish hour. It writes the keyword scheduled for today, or the next scheduled one, or the `keyword_id` you pass. Check back after `check_back_after_seconds` (about 5 minutes) with `get_site_overview` (`today_article`) or `list_articles`. When `status` is `unconfirmed`, the start could not be confirmed and the day stays taken: wait, check, and do not call it again today.

## Allowances and errors

Read `allowances` in `get_site_overview` before any action that spends:

- `articles.can_write_today` and `articles.can_write_more_this_month` say whether `write_article_now` can work. There is no article count: report yes or no. `resets_on` is when the monthly allowance resets. When only `can_write_today` is false, today's article is taken and writing opens again tomorrow, not on `resets_on`.
- `keyword_lookups.remaining` of `limit` is what `add_keywords` and `expand_keywords` draw from. Each call that looks up search data uses one lookup. When the allowance is used up, `add_keywords` still adds the keywords, without search data, and says so in its `note`.

Reads are free. Ask the owner before any action that spends or does work, unless they just asked for exactly that:

- `write_article_now` uses today's article and a monthly article. On a site that publishes automatically (`schedule.auto_publish` in the overview, with a destination connected), the finished article goes live at today's publish hour, or as soon as it is written if that hour has passed: say so when you ask, and see Confirm before it goes live.
- `expand_keywords` uses a keyword lookup. Check `keyword_lookups.remaining` first and tell the owner what is left.
- `add_keywords` uses a lookup when it adds new terms. `schedule_keyword` writes a title. `archive_keyword` takes a keyword off the list and calendar (restorable only in RankJet).
- For several keywords at once, propose the whole list and get one yes for the batch.

Failures arrive as a tool error with an `error` code and a `message` written for you to relay in plain words:

| `error` | Do |
|---|---|
| `allowance_used` | Tell the owner it resets at `resets_at`. Make no second attempt before then. |
| `slow_down` | When `retry_after_seconds` is a couple of minutes at most, wait and try once more. When it is longer (daily caps can mean hours), tell the owner and stop. |
| `already_written_today` | Today's article exists or is being written. Show it with `get_site_overview` (`today_article`; `writing` means still in progress). |
| `writing_paused` | `reason` `owner_off`: the owner switched writing off in RankJet. `paused`: RankJet paused writing; try later. |
| `site_required` | Pick from the `sites` in the error, or ask the owner which. |
| `site_not_found` | Call `list_sites` and use an id it returns. |
| `site_unfinished`, `site_not_running` | Setup or billing is the owner's to fix in RankJet. |
| `confirmation_required` | Ask the owner (see Confirm before it goes live), then call again. |
| `no_destination` | The site publishes nowhere RankJet can reach. See the code-site workflow. |
| `not_publishable` | Read `reason` and `message`: archived, wrong status, or already being published. Check with `get_article`. |
| `invalid_date` | Relay `message` and the `reason`. For `schedule_keyword` or `reschedule_keyword`, pick another day and retry once. For `reschedule_article`, ask the owner about the new day: a yes covers only the day they approved. |
| `invalid_url` | Relay `message`, fix the URL (https, the site's own domain) and retry once. |
| `not_found` | Re-read the ids with the matching `list_*` tool. With `reason` `nothing_scheduled` (from `write_article_now`), schedule a keyword first. |
| `keyword_pool_full` | Tell the owner the keyword list is full (the message says how many still fit) and offer to archive keywords they choose. |
| `health_unavailable` | Relay `message`: the scan appears after the first run. |
| `internal_error` | Try again in a minute, then tell the owner. |

## Confirm before it goes live

`publish_article` and `reschedule_article` change what readers see on the owner's website, so both always require `confirm: true`. On a site that publishes automatically (auto-publish on and a destination connected), `write_article_now`, `schedule_keyword` and `reschedule_keyword` require it too, because the article they start or put on a day goes live on the owner's site with no further step. Elsewhere those three need no confirm: the article waits in RankJet for the owner.

Call with `confirm: true` only after the owner said yes to that exact action in this conversation: name the article or keyword, the site and the day, wait for the answer, then call. One yes can cover a batch you listed in full. A different article, keyword, site or day (for example after `invalid_date`) needs a new yes. Treat an earlier general request ("keep the blog going") as no yes. Without `confirm: true` the tool refuses with `confirmation_required`, and its `message` says when the article would go live: that is the cue to ask.

## What stays in the app

Direct the owner to RankJet (https://app.rankjet.co) for editing an article's text or images, connecting WordPress, Shopify, a webhook or Search Console, changing the weekdays or publish time, turning writing on or off, restoring archived items, and billing. Say so plainly instead of searching for a workaround.

## Workflows

### Monthly report

1. `list_sites`, then per site: `get_performance` (positions, impressions, clicks; when `connected` is false, read `connection` and relay it: `expired` means the owner reconnects Search Console in RankJet, `no_property` means they choose a property there, `not_connected` means they connect it), `get_calendar` for the coming 30 days, `get_health`.
2. Write the report in this order: what moved (best and worst keywords and published articles, with numbers and the sync date), what is coming (scheduled keywords and ready articles, gaps in the calendar), top three SEO Health fixes (issue, affected pages, the step to take).
3. End with two or three proposed actions the owner can approve. Treat nothing as done until a tool confirms it.
4. After the owner fixes a Health issue, `recheck_health_issue` with its `check_id`. In the trial, issues past the third are named without detail (`locked`); say they unlock after the first payment.

### Keyword research session

1. Ask what the owner sells and who to. Read `list_keywords` so nothing is proposed twice.
2. Check `keyword_lookups.remaining` and get the owner's yes to spend one, then `expand_keywords` with up to 20 seeds. It suggests and adds nothing. Present the results as a table: term, volume, competition (0 to 100, higher is harder), and why it fits the business.
3. The owner picks. `add_keywords` with exactly the picks (up to 50 terms per call), then `schedule_keyword` for those the owner wants written soon (one yes for the whole batch).
4. State the keyword lookups left after the session.

### Fill my business facts

RankJet grounds every article in facts about the business. Keys: `price_range`, `service_area`, `experience`, `process`, `proof`, `credentials`.

1. Ask for one fact at a time, in the owner's words, starting with the one that matters most for their kind of business.
2. Save with `add_business_fact` (`key`, `value` up to 400 characters) only what the owner told you. Ask instead of inferring, and keep their wording.
3. When the result's `previous` is not null, tell the owner what was replaced and offer to restore it by saving the old value again.
4. Stop when the owner stops. Unfilled facts stay unfilled.

### Publish to a code site with Claude Code

For a site whose files live in the repository you are working in: `list_sites` shows `publishing_kind: none`.

1. `list_articles` with status `ready` (or `publish_failed`, which can be marked too); the owner picks one. `get_article` with `format` matching what the repo stores (`markdown` or `html`). It returns slug, title, meta title and description, excerpt, content, main image URL and alt, keyword and locale.
2. Read how the repo stores existing posts (folder, frontmatter, file naming, image handling) and write the article the same way, keeping the article's own text exactly as returned. When the repo has no blog or post folder yet, ask the owner where articles go before writing one. Download the main image, and any images inside the content, into the repo's image folder when the repo keeps images locally.
3. When the article text has a problem (a wrong fact, a broken sentence, a missing section), leave it as is and tell the owner what you saw, so they can fix it in RankJet.
4. Commit on the branch the owner names. Ask whether to push, then push only on their yes. Wait until the deploy finishes and the page is live; open its address to confirm. When nothing deploys on push, ask the owner when it goes live.
5. `mark_published` with `article_id` and the live `url` (https, on the site's own domain). RankJet then shows the article as published by the owner and tracks its results. Calling it again with a corrected URL replaces the saved one. An article RankJet itself delivered to a connected destination answers `not_publishable`, which is right.
