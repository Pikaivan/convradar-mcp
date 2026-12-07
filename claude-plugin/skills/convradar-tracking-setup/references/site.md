# Walking the site for actions to track

## How to read a page

Fetch the full HTML with your browser or web fetch. When neither can read it, call `cr_capture_via_web_fetch` with the page URL and capture set `CS-landing-page`; read later chunks with `html_offset_chars`. Read links, buttons, forms and embeds, including the header, footer, sticky bars and pop-ups. Prices or buttons that scripts add after load need the browser.

Pages to read, in this order, stopping when new pages add no new action:
1. the home page;
2. pages the plan's rows name in `where` and the path families in `site_structure`;
3. contact, pricing, booking, quote, cart and checkout pages, and each page a main button leads to;
4. one page of each template the site repeats (a product, a service, a blog post).

Never submit a form, log in or buy anything. Note what a form's button promises and where its `action` points instead.

## What to look for and the event to ask for

Use the plan's event name when the plan has the row. Otherwise GA4's recommended names first, then snake_case: a letter first, letters, digits or `_`, up to 40 characters. Parameters never carry names, emails or phone numbers of visitors.

| On the site | Event | What to ask `cr_draft_tag` for |
|---|---|---|
| `tel:` links | `click_phone` | clicks on links starting `tel:` on every page |
| `wa.me`, `api.whatsapp.com` links | `click_whatsapp` | clicks on links containing `wa.me` or `api.whatsapp.com` |
| `mailto:` links | `click_email` | clicks on links starting `mailto:` |
| Telegram, Viber, Messenger links | `click_whatsapp` (the plan's name for any messenger link) | clicks on links containing `t.me`, `viber:` or `m.me` |
| Main call-to-action buttons (Get a quote, Start trial) | the plan's name, else `cta_click` | clicks on the button whose text is "<text>", on <path> |
| Plan or tariff buttons on a pricing page | `select_plan` | clicks on the buttons "<text>" on <pricing path> |
| A form that leads to a thank-you page | `generate_lead`, `sign_up` or the plan's name | a page view of <thank-you path> |
| A form that stays on the page | none from a tag | the developer sends the event; or GA4 form interactions, which `cr_draft_tag` returns as a GA4 setting for Apply |
| Booking widgets (Calendly, iframes from another domain) | `book_meeting` or `book_appointment` when a confirmation page loads on the site, else `cta_click` on the button that opens it | what happens inside another domain's frame is out of reach |
| Downloads (`.pdf`, `.zip`, price lists) | `file_download` | clicks on links ending `.pdf` (GA4 enhanced measurement may count it already: check step 2) |
| App Store and Google Play links | `app_store_click` | clicks on links containing `apps.apple.com` or `play.google.com` |
| Links to marketplaces and partners | `click_outbound` | clicks on links to other domains |
| YouTube embeds | `content_play`, or GA4's `video_start` when enhanced measurement already sends it | YouTube video plays on <path> |
| A single-page app (the URL changes without a page load) | `page_view` | route changes |
| Long pages where reading matters | `scroll_depth` | scroll to 50 and 90 percent on <path> |
| Engagement in the first seconds | `timer_5s`, `timer_10s`, `timer_30s` | a timer 5, 10 and 30 seconds after any page loads, once per page |
| Cart, checkout, purchase on a store | `add_to_cart`, `begin_checkout`, `purchase` | not a click tag: the platform's GA4 integration or the developer sends them with value and items; list them for the developer |

A Google Ads conversion on any of these: add the Conversion ID and label the user gives to the same request.

## Deciding what is a gap

- Tracked: a GA4 event with a 28-day count from step 2 that fires on this action, or a container tag that sends it. Count both GA4 enhanced measurement (`click`, `file_download`, `scroll`, `form_start`, `form_submit`, `video_start`) and the site's own code.
- In the plan: a P1 or P2 row with the same event or the same action in `where`.
- A gap the plan missed: on the site, not tracked, not in the plan. Mark it "not in the plan" in the table.
- One action, one event. Do not draft a second event for an action already tracked under another name; say which name records it.
