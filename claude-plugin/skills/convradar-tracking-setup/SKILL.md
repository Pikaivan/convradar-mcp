---
name: convradar-tracking-setup
description: Use when the user asks to set up, finish or fix the tracking of their site end to end, for example "set up tracking", "track everything that matters", "what is missing in my tracking", "tag the site from the plan", "настрой трекинг", "добавь всё, чего не хватает". Reads what the Tag Manager container and GA4 record now, the ConvRadar tracking plan and the live site, finds every conversion action that is not tracked, including ones the plan missed, then drafts, creates, publishes and checks the Tag Manager tags one group at a time, each write on the user's word. Not for analytics questions, conversion audits or one quick tag (call cr_draft_tag for that).
---

# ConvRadar: tracking set up end to end

Goal: in one conversation, every action on the site that leads to a sale or a lead is tracked in GA4 and checked in realtime. Start from what runs now, add what the plan and the site show is missing, and change nothing without the user's word.

Read `references/site.md` before step 4.

## Rules for every step

- Each write needs the user's own yes for that item: `cr_create_tag` for one draft, `cr_publish_tag` for one version, `cr_rollback_tag` for one version. A yes to one is not a yes to the next, and never publish several versions in one go.
- Name what changes before asking: the events, the pages, the version number.
- A tag is live and working only after `cr_check_tag` saw its event. Before that say "published" or "created", never "working".
- One ConvRadar version can wait for Publish at a time; a new draft is refused while one waits.
- Limits come from the answers: `drafts.used` of `drafts.limit` on each draft (3 a day on Free, 20 on paid plans); 10 creates per account in 24 hours; up to 8 rows per draft and 500 characters per request. On Free every connector call counts toward the weekly limit. On status `weekly_limit` or `rate_limited`, stop and give the tracking page (`edit_access.page`), where Publish and Roll back still work by click. On `daily_limit`, no new draft until the answer's window resets: publish and check what was created.
- `ga4_rows` (key events, thank-you page rules, form interactions) change GA4 only when the user clicks Apply on the page the answer links to. Never say they are applied.
- Any answer with status `not_in_grant`: the container is under another Google account. Give the answer's allow-edits link and stop.
- When a Tag Manager tool is not in your tool list, give `edit_access.page`: the same step is a click there.

## 1. Account and access

Call `cr_get_account_info`.
- `ga4_access` present with a `status` other than `active`: GA4 reading is off. Say so with the date, give the reconnect link from the answer and stop.
- `gtm_on_site` is `no`: the home page loads no Tag Manager container. ConvRadar can add no tags until the site's developer adds one. Run steps 2 to 4 as a report and give the GA4 settings rows; skip the tags.
- `edit_access.tag_manager` is not `on`: give the answer's allow-edits link and wait until the user says they allowed edits.
- `waiting_publish` has a version: name its version and events and ask whether to publish or discard it. On the user's word call `cr_publish_tag` or `cr_rollback_tag` with its `fix_id`, then step 7 for a published one.

## 2. What runs now

1. `cr_get_tag_manager`: the live version, GA4 tags and the events they send, tags sending to another GA4 property's measurement ID, page_view sent twice, paused tags, consent settings. Problems here are not fixed by new tags: note them for step 8.
2. `cr_describe_data`: the event names GA4 recorded. Then `cr_query_metrics` with metric `event_count` and dimension `event_name` for the last 28 days. An event with a count is tracked; one at zero or absent is not.

## 3. The plan

Call `cr_get_tracking_plan`.
- Not in your tools, or `not_in_plan` (Free): give the answer's plans link once, then use the site walk in step 4 as the only list.
- `none`: `next_tool` is `cr_build_tracking_plan`. Build only when the user agrees: it spends a build and takes about 10 minutes. Do step 4 meanwhile and read the plan when it is ready.
- Keep P1 and P2 rows whose `today` starts with `missing` or `partial`; give the count of P3 rows only.
  - `Tag Manager tag` and `Tag Manager listener`: candidates for step 5.
  - `GA4 Admin key event` and `GA4 Admin rule`: the user applies them on the tracking page (the row's fix link).
  - `site developer` and `by hand (GTM or GA4 Admin)`: list with the row's fix link, which holds the developer's list.

## 4. The site

Walk the site as `references/site.md` says: the home page, the pages the plan's rows and `site_structure` name, and every page one click from a conversion. List each action a visitor takes toward a sale or a lead. For each one decide:
- tracked now (a container tag or a GA4 event with a 28-day count from step 2);
- in the plan as missing or partial (step 3);
- or on the site and in neither: a gap the plan missed. Add it to the list with the event name `references/site.md` gives.

## 5. The list, then drafts

Show one table: action, where on the site, event name, tracked now (count) or missing, source (plan row or "not in the plan"), who adds it. Ask to start with the first group.

Order: P1 rows, then the gaps the plan missed, then P2 rows. Call `cr_draft_tag` with up to 8 rows in plain words: event name, when it fires, where (page path, button text, link prefix). Show the `diff`, every `warnings` line, each part's verdict (`already_tracked` with its number, `create`, `ask` with its `question`, `refuse` with its `reason`) and any row's `dropped`. Settle every `ask` with the user; the answer goes into a new draft.

## 6. Create, then publish

1. On the user's word, `cr_create_tag` with the draft's `request_id`. The version is not live.
2. Name its events and ask whether to publish it now. On a yes, `cr_publish_tag` with its `fix_id`.
   - `publish_role`: the Google account that allowed edits cannot publish here. Give the answer's version link; someone with Publish permission publishes it.
   - `conflict`: another version went live or was created since. Give the answer's text; nothing went live.
   - `temporarily_unavailable`: do not call again. The tracking page shows within a minute whether it went live.
   - `needs_auth`: give the answer's allow-edits link.

## 7. Check in GA4

Ask the user to do each action on the site once (click the button, send the form), then call `cr_check_tag` with the `fix_id`. Report each event as seen N times, or not seen with the visits in that period. Not seen with visits: a consent banner sends events only from visitors who accept, so ask the user to accept it and try again. If the user says the site broke or an event is wrong, offer `cr_rollback_tag` with that `fix_id`; on a yes, call it. Then the next group from step 5.

## 8. Finish

One short table per event: live and seen; published, not seen yet; created, waiting for Publish; GA4 setting waiting for Apply (its link); for the developer (the fix link); declined by the user. Then the container problems from step 2, each with what to change. If tags changed the tracking, offer a new plan build (`cr_build_tracking_plan`, on the user's word) so the plan shows them as tracked.

Keep every reply short: what the tools returned, the links, one question.
