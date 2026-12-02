---
name: generate-linkedin-news
description: "Generate a LinkedIn news post and matching headline image for the news discussed at a weekly Python + AI Office Hours session. Use when asked for a LinkedIn news roundup, linkedin_news_post.md, a news screenshot for LinkedIn, a screenshot-friendly version of the weekly roundup page, or office-hours-news-linkedin.png."
argument-hint: "Office-hours date (YYYY-MM-DD), or use the current session context"
---

# Generate LinkedIn News Post and Image

After office hours, create two artifacts in `office-hours/YYYY_MM_DD/`:

1. `linkedin_news_post.md`: the news links discussed that week, grouped by topic.
2. `office-hours-news-linkedin.png`: a headline-only image of the same groups, built from `office-hours-news-linkedin.html`.

There are two layouts. Ask which one Pamela wants if it's unclear:

- **Topic groups** (default): a post listing the news links, grouped by topic. Follow the Procedure below.
- **Roundup columns**: a post announcing the week's roundup webpage on GitHub Pages, with an image that mirrors that page's three columns. Follow [Roundup columns layout](#roundup-columns-layout).

## Inputs

- `index.html` (or the slide content in `raw.md`): the roundup prepared before the session.
- The Discord chat in `raw.md` or `live_chat.md`: news links shared during the session, such as same-day launches.
- The YouTube recording URL from `raw.md`.

In the topic groups layout, leave out the "What I've Been Up To" items and upcoming events. They are Pamela's own work, not news.

## Procedure

### 1. Draft the post

Write `linkedin_news_post.md` using the format below.

- Group links into 5–7 logical topics, such as Frontier labs, Microsoft Foundry, GitHub Copilot, Python packages, AI safety, and AI engineering practices. Choose groups that fit the week's news.
- Put the biggest news first. Same-day model launches go at the top of their group.
- Add important news links shared in chat, including the official announcement from the lab that made the launch.
- Use full URLs. LinkedIn shortens them when posting. If Pamela pastes Outlook Safe Links (`safelinks.protection.outlook.com/?url=...`), decode them to the original URL.
- Write headlines that name the concrete change, such as "GitHub Copilot app adds Azure DevOps, GHES, and browser use" rather than "GitHub Copilot app: Microsoft Ignite releases."
- Keep the intro accurate for every link. If the coverage window includes a big event like Ignite plus other news, don't imply everything came from that event.
- Use 🎥 for the recording line. 📹 can get corrupted in the file.

### 2. Wait for Pamela's edits

Pamela usually rewrites the intro and removes some links. Before building the image, re-read `linkedin_news_post.md` and use only the groups and links that remain.

### 3. Build the image page

Copy [template.html](./template.html) to `office-hours/YYYY_MM_DD/office-hours-news-linkedin.html` and fill it in:

- Replace `{{DATE_RANGE}}` with the roundup range, such as `Sept 15–22`. Keep the heading exactly `AI Engineering News: <range>`, with no emoji, subheading, date badge, or footer.
- Add one `<article>` per group, in the same order as the post, and give each group a different color class. Don't add item counts to the group headers.
- Include headlines only. Links cannot be clicked in an image.
- Combine closely related items into one headline. For example, "Foundry agents gain routines" and "Foundry hosted agents add egress controls" become "Foundry agents gain routines and egress controls."
- Keep every headline and column header to one line. Shorten long headlines while keeping them specific, for example "Copilot runtime ported to Rust, using Copilot" instead of "GitHub ported the Copilot runtime to Rust, using Copilot." Avoid vague shortenings like "Copilot app reaches more repos"; name the features instead.
- Six groups fit the 3×2 grid best. With a different number of groups, change `grid-template-columns` so rows stay balanced.
- Aim for the same number of items in each group so boxes in a row fill evenly. If a group comes up short, offer Pamela a few candidates from the session (items discussed or shared in chat) to add to both the post and the image.

### 4. Screenshot and verify

```bash
uv run .agents/skills/generate-linkedin-news/screenshot.py \
  office-hours/YYYY_MM_DD/office-hours-news-linkedin.html \
  office-hours/YYYY_MM_DD/office-hours-news-linkedin.png
```

The script renders a 1600px-wide viewport at 2x, waits for the Sora web font to load, and crops the image to the page content. It exits with an error and lists any heading or headline that wraps. Shorten those items and re-run it until it passes.

View the PNG to confirm that boxes in each row line up.

## Post Format

```text
<Short intro line about the week's news>
Here's the news we discussed in my weekly office hours-

🔬 Frontier labs:

"Headline"
https://example.com/full-url

☁️ Microsoft Foundry:

"Headline"
https://example.com/full-url

🎥 Watch this week's office hours where we discussed the news:
https://www.youtube.com/watch?v=VIDEO_ID

💬 See the write-ups and recordings all my weekly office hours:
https://aka.ms/pythonai/oh/links
```

End with the recording link and `https://aka.ms/pythonai/oh/links`. Do not use `http://aka.ms/pythonai/oh`.

## Roundup columns layout

Use this layout to point readers at the published roundup page instead of listing links. It can be posted the same day, before the recording is up.

### Post

Write `linkedin_news_post.md` in this format:

```text
🗞️ This week's AI news roundup from my Python + AI office hours is now a webpage you can browse anytime!

<One or two sentences on what the roundup is.>
https://pamelafox.github.io/office-hours-writeups/office-hours/YYYY_MM_DD/

A few highlights from this week:

<emoji> <highlight>
<emoji> <highlight>
<emoji> <highlight>
<emoji> <highlight>

Want past weeks too? Browse every roundup here:
https://pamelafox.github.io/office-hours-writeups/

Join us live every Tuesday at 11 AM PT: http://aka.ms/pythonai/oh
```

- Pick 4 highlights from the Microsoft / GitHub and Industry columns, mixing both. Each highlight can add a detail from the item's link text.
- Skip anything Pamela already posted about separately that week.

### Image

Copy [template-columns.html](./template-columns.html) to `office-hours/YYYY_MM_DD/office-hours-news-linkedin.html` and fill it in from that week's `index.html`:

- Replace `{{DATE_RANGE}}` with the roundup range, such as `Oct 6–13`.
- Keep the three columns in the page's order: 🏢 Microsoft / GitHub, 🌐 Industry, 👩‍💻 What I've Been Up To. Include every item, headlines only, and update each `N items` count.
- Fit each headline on one line, about 43 characters at most. For example, "VS Code 1.141 adds Copilot harness + sandbox" instead of "VS Code 1.141 adds Copilot harness and local sandboxing".
- Fill the Upcoming events list from the page's events table, one `<li>` per event, as `<b>Date</b> Event, Location`. Leave out the recurring weekly office hours row.
- The events list balances the shorter third column. If that column is still much shorter or taller than the others, add or drop events.

Then run the same screenshot command as step 4. It also checks that event rows don't wrap.

## Style Decisions

The templates encode choices Pamela made after comparing many variants. Keep them unless she asks otherwise:

- Heading: Sora 600 from Google Fonts at 4rem. She found the system fonts she compared too blocky.
- Topic groups heading: `AI Engineering News: <range>` with no emoji, because the news is now more about AI than Python. The roundup columns template still uses the black-silhouette 🐍 and `Python + AI Weekly News`.
- Light dotted background, white cards, and column headers filled with the group color.
- Font sizes are close to the largest that fit on one line at 1600px: heading 4rem, column headers 1.9rem, headlines 1.25rem in topic groups (1.15rem in roundup columns).
