---
name: setup
description: Set up Relvato website monitoring for the site this repository deploys — add the site, pick monitors for what matters, run the public ones right away and show the results, then prove ownership (in the code where possible, or through Google Search Console, Bing, DNS or the WordPress plugin) so the monitors run on their own. Use when the user wants to monitor their site, app or store with Relvato.
argument-hint: "[site URL]"
---

# Set up Relvato for this project's site

Use the Relvato MCP tools (`list_sites`, `add_site`, `start_monitoring_for_goals`, `list_checks`, `add_checks`, `trigger_scan`, `list_runs`, `verify_site`). Call Relvato's checks **monitors** when talking to the user.

Show the user real results before asking them to do anything: run the public monitors first, then make the case for proving ownership, once.

## 1. Find the site's address

Use `$ARGUMENTS` if given. Otherwise look for the production URL in the project: `homepage` in `package.json`, a `CNAME` file, `vercel.json` / `netlify.toml` / `wrangler.toml`, the framework config (`siteUrl`, `metadataBase`, `site:` in Astro), or the README. Don't open `.env` files. If you find none, or several, ask the user which address to monitor. It must be the live public site, not localhost.

## 2. Add the site (or reuse it)

Call `list_sites`. If the site is already there and ready, use it and skip to step 4. If the account has no site yet, `list_sites` says so.

Otherwise call `add_site` with the URL and `platform`: `wordpress` for a WordPress site, `other` for anything else. If the call fails because the user isn't signed in, tell them to run `/mcp`, choose the Relvato server and sign in (there's a free plan), then try again.

## 3. Choose monitors

Ask what matters most, for example sign-up or login, checkout, page speed, search visibility or security. Then call `start_monitoring_for_goals` with those goals. Use `list_checks` + `add_checks` instead when the user names specific monitors. Tell the user what was added and anything their plan doesn't include. Until the site is proven, the monitors are added but don't run on their schedule yet (`scheduleStarts`): never say the site is being monitored before that.

## 4. Run the public monitors now

The answers from `add_site` and from adding monitors carry a `nextAction`: follow it. Offer to run the site's public monitors now (uptime, SSL, DNS, SEO, speed, accessibility and more; they count toward the monthly quota, so ask first), then call `trigger_scan` for the site. These are real runs on the live site, not a test or a preview.

- Its `firstResults` are already in: show them straight away.
- Tell the user what its `tellUser` says about how long the rest take. You can't message them when the runs finish, so say so: in that many minutes they can just say "show my results". Don't poll continuously; if you check `list_runs` yourself, do it every couple of minutes.
- Report each result, and for any failure offer `/relvato:fix-failure`.

## 5. Why prove ownership, and how

After showing the results, tell the user once what proving ownership adds for this site: `setup.whyProve`, naming two or three of `setup.unlocks` (monitoring on a schedule, alerts when something breaks, re-runs after every deploy, the monitors that act on the site…), and saying when one needs a higher plan.

Then list every way to prove it from `setup.proofOptions`, not just one, easiest first:

- **The site's code is in this repo** (not WordPress): offer to add `setup.domainVerification.metaTag` to the `<head>` of the homepage, in the root layout or `index.html`. Show the exact edit and make it only when the user agrees. It works once the change is **deployed**: ask the user to deploy, then call `verify_site` with `method: "meta"`.
- **Already in Google Search Console as an owner, or verified in Bing Webmaster Tools:** nothing changes on the site. The user signs in there with an owner's account from the site's Relvato page, then call `verify_site` with `method: "gsc"` or `method: "bing"`.
- **The domain is on Cloudflare** (an active zone in the user's Cloudflare account): nothing changes on the site either. The user connects that Cloudflare account from the site's Relvato page (Settings → Cloudflare; the access is read-only), then call `verify_site` with `method: "cloudflare"`. A zone that's still pending doesn't count. Connecting Cloudflare also adds the **Visitor errors (Cloudflare)** monitor, which watches the server errors real visitors get, from the site's Cloudflare traffic.
- **No access to the code, or the user prefers DNS:** give them the TXT record (`dnsTxtHost`, `dnsTxtValue`) to add at their DNS provider, then call `verify_site` with `method: "dns"`. DNS can take a few minutes to update.
- **WordPress:** the Relvato plugin is the proof. The user installs it from WordPress.org, activates it and clicks **Connect with Relvato** on its page in WordPress. Then call `verify_site`.

If `verify_site` comes back not ready, show its `hint` and wait for the user before retrying. Never say ownership is proven before `verify_site` does.

Finish with the site's Relvato page link and a one-line summary of what runs now and what starts once the site is proven.
