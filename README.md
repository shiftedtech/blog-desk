# Blog Desk

**A few words in. A researched, Google-ready blog post out.**

Blog Desk is a page pinned in Claude. You type a topic (or paste a link), and a background agent finds what people really search on Google, checks every fact on trusted sources, writes the post, and puts it in a Draft Doc for the business owner. When the owner says OK, one button builds the page on the website and asks Google to index it.

Made by [@careershifttechguy](https://www.instagram.com/careershifttechguy/) with Claude. See how it works: https://shiftedtechsg.com/blog-desk/

## How it works

1. **You** type a few words and pick the website.
2. **The desk** reads Google's search suggestions and picks one phrase real people type.
3. **The desk** checks every claim on trusted sources (official pages, named studies, proper reporting) and on the business's own site.
4. **The desk** writes the draft: answer first, the search phrase where it counts, three quick answers, the business's own call to action. Anything it couldn't confirm is marked `[BOSS CHECK]`.
5. **You** send the Draft Doc to the owner and press **Owner approved** once they say OK.
6. **The desk** publishes, checks the live page, and requests indexing in Google Search Console.

## What's in this repo

| File | What it is |
|---|---|
| `skill/SKILL.md` | The rules the desk writes by. Add it to Claude as a skill. |
| `desk/index.html` | The desk page. Publish it as a Claude page with a database and the Claude Code Remote connector's `fire_trigger` tool, then pin it. Edit `CLIENTS` for your websites. |
| `agent/agent-prompt.md` | Instructions for the "Blog Desk Agent" scheduled task that does the work. |

## Set it up

1. In claude.ai, add `skill/SKILL.md` as a skill and fill in your business details.
2. Ask Claude to publish `desk/index.html` as a page with a database (`db`), `user`, and `mcp` for the Claude Code Remote connector's `fire_trigger` tool. Pin it.
3. Ask Claude to create the "Blog Desk Agent" scheduled task from `agent/agent-prompt.md`, then save its task id in the desk's database at `config/agent` as `{ "triggerId": "trig_…" }`.
4. Type a few words and press **Write the blog**.

## The rules it never breaks

- No made-up numbers. Every statistic comes from a source it opened.
- No weak sources: official pages, studies and proper reporting only.
- Nothing goes live without the owner's OK.
- Never copies someone else's post. A competitor's post can spark a topic; the words are always new.
- Only states services, times and promises the business's own site already says.

## License

MIT
