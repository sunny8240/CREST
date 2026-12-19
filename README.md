# CREST · Cybersecurity club website

CREST is a student cybersecurity community website. It brings workshops, capture the flag (CTF) events, registration pages, and learning resources together so students can find an event or a topic to explore.

**HTML · CSS · JavaScript · Vercel**

## Explore the site

| Visitor goal | Where to start |
| --- | --- |
| Learn about the club | [Homepage](index.html) and [team](pages/team.html) |
| Find an activity | [Events directory](pages/event/events.html) |
| Review a registration flow | [Event registration](pages/event/event-registration.html) and [CTF registration](pages/event/ctf-registration.html) |
| Study independently | [Learning resources](pages/resource.html) |
| Get involved | [Membership page](pages/join.html) |

## Implementation

The site uses separate HTML pages and browser-side JavaScript. The homepage includes a canonical URL, and the [sitemap](sitemap.xml) lists pages for search engines. The [Vercel configuration](vercel.json) sets response headers and caching rules for static assets.

## Run locally

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8000/). Serving the repository root lets the browser resolve paths such as `/js/home.js` from nested pages.

## Updating event content

1. Check dates, venues, and registration links in the events directory.
2. Preview the homepage and event pages at desktop and phone widths.
3. Check form validation with sample data. Confirm how submissions are handled before opening registration.
4. Update the sitemap if a public page moves.

## Credits

Thanks to CREST members and contributors for the club content and feedback.

Copyright © 2024 CREST Cybersecurity Club. All rights reserved.
