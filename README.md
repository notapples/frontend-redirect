<p align="center">
  <img src="assets/project-logo.png" width="128" alt="Frontend Redirect logo">
</p>

# Frontend Redirect

[![Install Frontend Redirect](https://img.shields.io/badge/Install-Userscript-2ea44f?style=for-the-badge)](https://raw.githubusercontent.com/notapples/frontend-redirect/main/frontend-redirect.user.js)

Needs a userscript manager — **recommended: [Violentmonkey](https://violentmonkey.github.io/) (open source)**; also works with [Tampermonkey](https://www.tampermonkey.net/) — then click the button and choose **Install**.

**Choose where links open, service by service.** Use this userscript (with Violentmonkey, recommended, or Tampermonkey) in a compatible browser to open Reddit and other public links in alternative frontends without editing each URL.

Frontend Redirect is a userscript that sends sites like Instagram, TikTok, and Medium to lighter, privacy-respecting alternative frontends instead of the originals. Reddit redirects to SafeReddit by default. If SafeReddit fails its availability check, the script tries the next preset automatically.

## Install

1. Install a userscript manager for your browser. **Recommended: [Violentmonkey](https://violentmonkey.github.io/) (open source).** Also works with [Tampermonkey](https://www.tampermonkey.net/).
2. Click the install link:

   **[Install Frontend Redirect](https://raw.githubusercontent.com/notapples/frontend-redirect/main/frontend-redirect.user.js)**

3. Your userscript manager will show an install screen — click **Install**.

That's it. The script updates itself automatically whenever a new version is published here.

## What it does

- **Redirects supported sites** to a privacy frontend when you open them or click a link to them.
- **Rewrites links on other pages**, so clicking a Reddit link in a search result takes you straight to the frontend.
- **Stays out of the way of logins** — the script skips common account routes and recognized authentication parameters.
- **Gives you the original back anytime:**
  - **Alt+click** a rewritten link to open the original site.
  - **Shift+Alt+C** copies the original link.
  - Add `?front=off` to any URL to skip the redirect once.

## Supported sites

| Site | Opens in |
| --- | --- |
| Reddit | safereddit.com |
| Instagram | kittygram.irelephant.net |
| TikTok (profile pages) | urlebird.com |
| Twitch | safetwitch.privacyredirect.com |
| Tumblr | tumblr.nerdvpn.de |
| Medium | scribe.privacyredirect.com |
| Quora | quetre.iket.me |
| Imgur | rimgo.manerakai.com |
| Stack Overflow & Stack Exchange | overflow.ducks.party |
| Genius | dumb.canine.tools |
| Goodreads | biblioreads.vercel.app |
| IMDb | libremdb.ducks.party |
| Reuters | neuters.de |
| Fandom / Wikia | breezewiki.com |
| Urban Dictionary | rd.bloat.cat |
| Bandcamp | tent.sny.sh |
| Pixiv | pixivfe.exozy.me |
| Bilibili | mikuinv.apicalshark.dedyn.io |
| SoundCloud | soundcloak.tijn.dev |
| DeviantArt | skunky.bloat.cat |
| Coub | koub.bloat.cat |
| Ultimate Guitar | freetar.de |

Off by default, but available in settings: **YouTube** (Piped), **YouTube Music**, **WolframAlpha**, and **Instructables** (no working public instance right now).

## Automatic failover in v1.8.0

For Reddit, Instagram, Twitch, Quora, Stack Overflow, Stack Exchange and Tumblr, your selected preset comes first. Reddit starts with SafeReddit, then tries redlib.privacyredirect.com, redlib.catsarch.com and red.artemislena.eu. Open **Configure services → Failover** beside a service to enter backup numbers in priority order. Leave the list blank to disable checks. Custom destinations and Direct mode skip checks.

When you open a supported original URL or click a rewritten link, the script checks one frontend homepage at a time. A 2xx response passes. Redirects, other status codes, network errors and timeouts count as failures. Each check gets up to three seconds. Successes are cached for one minute and failures for ten minutes. The next navigation after cooldown retries the preferred site. There is no background polling.

If all checks fail, **Retry** ignores cached results. **Destinations** lets you change the preferred site, then reload. The script never chooses Direct as an automatic fallback. Open the original link again if you're already on a broken frontend. Browser context-menu actions can bypass click checks.

Violentmonkey (or Tampermonkey) may ask for new permissions to check the listed hosts and open links in new tabs. Checks request only the homepage without cookies or the requested post or search query. Each contacted host can see your IP. A healthy homepage does not guarantee that a particular post will load. A site that redirects its homepage or blocks checks may appear unavailable.

## Settings

On any ordinary webpage, open Violentmonkey (or Tampermonkey) and select **Frontend Redirect: Reddit destination** or **Frontend Redirect: Configure services**.

- Choose **Direct (no redirect)** to use the original website.
- Pick a listed frontend or **Custom HTTPS site…** and enter a hostname such as `example.org` or an HTTPS origin such as `https://example.org/`. The site must support the corresponding frontend routes.
- Changes save immediately. Reload existing pages to refresh their links. If you are stuck on a failed frontend, open the original URL again after changing the setting.

The **Instance settings** menu also lets you reset individual services. Existing custom hosts and opt-outs are preserved.

## Good to know

- The frontends are public instances run by volunteers. They are directory-listed, not guaranteed — if one is down, pick a fallback in settings or turn that site off.
- Direct navigation may contact the original site before the userscript runs. A frontend can see your connection and the requested path and query. Filters are best-effort. Avoid using redirects for sensitive links.
- Frontends can change or shut down over time; instance choices are updated in new versions of the script.

## Frequently asked questions

### How do I redirect Reddit links to Redlib automatically?

Open **Frontend Redirect: Configure services**, choose a Redlib instance for Reddit and reload open tabs. Other services keep their own settings.

### What happens when SafeReddit is down?

With failover enabled, the script checks the next preset in your list. A responsive homepage can still have a broken post. [Change the backup order](#automatic-failover-in-v180) or switch Reddit to **Direct (no redirect)**.

### Can I use my own frontend for just one site?

Yes. Choose **Custom HTTPS site…** for that service. Custom destinations skip automatic checks. Only use a host you trust with the links you visit.

## License

[MIT](./LICENSE)
