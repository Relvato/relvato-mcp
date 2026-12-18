# Relvato

Website monitoring your AI assistant can run: add a site, set up and tune its monitors, run them, explain what broke and fix it with you.

[Developer docs](https://www.relvato.com/developers) · [relvato.com](https://www.relvato.com) · [Privacy](https://www.relvato.com/privacy)

---

[Relvato](https://www.relvato.com) is a website monitoring platform. Its monitors cover uptime and SSL; user flows like
sign-up, login, cart and checkout; security (vulnerable plugins, signs of a hack, changed files, new admins); Core Web
Vitals and real-user speed; visual regressions and broken links; SEO and AI search, including your Google Search Console
and Bing Webmaster Tools numbers; domain, DNS and email records; and legal compliance (cookie consent, accessibility).
They run in a real browser on any website, go deepest on WordPress and WooCommerce, and run again every time the site
changes.

## Skills

| Skill | What it does |
| --- | --- |
| `site-health` | Reports how a site is doing across all its monitors (uptime, user flows, security, speed, SEO, design, domain, compliance) and what needs attention first. |
| `search-traffic` | Explains the site's Google Search Console and Bing Webmaster Tools numbers against its usual: clicks, impressions, position, pages in the index, the pages and queries losing ground, and what changed on the site before a drop. |
| `security-review` | Reviews the security monitors: vulnerable plugins, signs of a hack, changed files, new admins and files left public, with what to do about each. |
| `setup` | Adds the site your project deploys, picks monitors for what matters, runs the public ones right away and shows the results, then explains every way to prove the site is yours. |
| `check-after-deploy` | Runs the site's monitors after a deploy, says how long they'll take, and reports what passed and what broke. |
| `fix-failure` | Diagnoses a failed run, finds the cause in your project's code, proposes the smallest fix and re-runs that monitor once it's live. |

You can also just ask, for example "Why did checkout fail on my shop last night?" or "Set up monitoring for my site".

## How it connects

This plugin connects Claude to Relvato's **hosted** [Model Context Protocol](https://modelcontextprotocol.io) server.
Nothing runs on your computer: the server runs at Relvato, and the first time you **sign in to Relvato** on Relvato's
own sign-in page. There's a free plan.

| | |
| --- | --- |
| **Endpoint** | `https://app.relvato.com/api/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth with your Relvato account (you can create a free one while signing in) |

The plugin has no code of its own: it adds that server and six skills, which are written instructions for Claude.
Claude sends your requests to that server only, after you sign in. How Relvato handles your data is in the
[privacy policy](https://www.relvato.com/privacy).

The same server works with ChatGPT, Grok, Perplexity, Cursor, VS Code and other assistants and editors. How to connect
each one is in the [developer docs](https://www.relvato.com/developers), with the full list of tools and the REST API.

## What the tools can start, send or change

Most tools only read your Relvato account. These ones do more, and Claude uses them only when you ask:

- **Start runs:** `trigger_scan` runs monitors against your website. Runs count toward your plan's monthly runs, so the
  skills ask before they start any.
- **Change your Relvato account:** adding a site or monitors, monitor schedules and options, alert timing, and which
  findings count (ignoring a finding stops it from alerting until you undo it).
- **Send:** `send_test_alert` sends one test message to the alert destinations you already set up, and
  `report_false_positive` emails a run's details and your note to Relvato's support team.
- **Change a WordPress site:** `apply_fix` (the one fix a run proposes) and `start_safe_update` (update or deactivate a
  vulnerable plugin) act on the live site through the Relvato WordPress plugin, only with your confirmation.

The tools never pay, change who receives alerts, or delete a site or your account. Approving file, script and DNS
changes, stopping quarantine mode and anything to do with billing stay in the Relvato dashboard, with a person looking.

## Limits

Requests are limited per workspace, per minute, across everything that reads your Relvato account: 30 a minute on Free,
120 on Pro, 600 on Business and 2,400 on Agency. Runs started from Claude count toward the same monthly runs as
scheduled ones. See [pricing](https://www.relvato.com/pricing).

## Support

- Questions and bug reports: [relvato.com/contact](https://www.relvato.com/contact), or open an issue here.
- Service status: [relvato.com/status](https://www.relvato.com/status).
- Security issues: please use the contact page, not a public issue.

## License

The Relvato service is proprietary and covered by its [terms](https://www.relvato.com/terms). The contents of this
repository are MIT-licensed (see [LICENSE](LICENSE)).
