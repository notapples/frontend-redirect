<img align="right" src="assets/project-logo.png" width="88" alt="Frontend Redirect logo">

# Frontend Redirect

Automatically open Reddit, Instagram, Medium and other public links in alternative frontends. This userscript redirects Reddit to **SafeReddit** by default. Prefer **Redlib**? Change Reddit alone and keep your other sites as they are.

**[Install Frontend Redirect](https://raw.githubusercontent.com/notapples/frontend-redirect/main/frontend-redirect.user.js)** · [Supported sites](#supported-sites) · [Settings](#settings) · [Privacy](#privacy)

## Install

1. Add [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/) to your browser.
2. [Open the userscript](https://raw.githubusercontent.com/notapples/frontend-redirect/main/frontend-redirect.user.js) and confirm **Install**.
3. Reload open tabs. Try a Reddit link in a search result to see the redirect.

The script handles direct visits and rewrites links on other pages. It skips common login and account pages and URLs with recognized authentication parameters.

## Settings

### How do I redirect Reddit links to Redlib automatically?

Open your userscript manager on a regular webpage. Choose **Frontend Redirect: Reddit destination**, pick a Redlib host and reload your tabs.

For other sites, open **Frontend Redirect: Configure services**. Each service saves its own choice immediately.

| Choose | Result |
| --- | --- |
| A preset | Open links on that frontend and use its configured backups when available. |
| **Direct (no redirect)** | Keep using the original website. |
| **Custom HTTPS site…** | Enter a trusted hostname or HTTPS origin such as `https://example.org/`. It must support that frontend’s URL paths. |

Use **Frontend Redirect: Instance settings** to reset individual services. Reload existing pages after making changes.

### Open or copy an original link

- **Alt + click** a rewritten link to open the original site once.
- Focus a rewritten link with **Tab**, then press **Shift + Alt + C** to copy its original URL.
- Add `?front=off` to skip a redirect once. Use `&front=off` if the URL already has a query string.

## Supported sites

The script enables the destinations below by default. Public hosts can change or go offline.

<details>
<summary>Show all default destinations, from Reddit to Ultimate Guitar</summary>

| Site | Default destination |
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

</details>

YouTube (Piped), YouTube Music, WolframAlpha and Instructables start disabled. Some need a custom host.

## What happens when SafeReddit is down?

The script checks the preferred homepage first, then tries backups in order. The default Reddit backups are `redlib.privacyredirect.com`, `redlib.catsarch.com` and `red.artemislena.eu`.

Open **Configure services → Failover** beside a service to enter backup numbers in priority order. Clear the list to turn off checks. Reddit, Instagram, Twitch, Quora, Stack Overflow, Stack Exchange and Tumblr support failover. Direct and custom destinations skip checks.

If all checks fail, choose **Retry** to ignore cached results or **Destinations** to change sites. The script never falls back to the original site automatically. If you’re already on a broken frontend, reopen the original URL.

<details>
<summary>How availability checks work</summary>

The script checks one homepage at a time during navigation. Each has three seconds to return an HTTP 2xx response. Redirects, errors and timeouts count as failures. A success lasts one minute in the cache and a failure lasts ten minutes. The next visit after that retries the preferred host.

There’s no background polling. Browser context menus can bypass checks, and a working homepage can still have a broken post.

</details>

## Privacy

Your userscript manager may request access to the listed hosts and permission to open tabs. Homepage checks omit cookies, post paths and search queries. Each host can see your IP address.

When you open a page, the frontend sees the requested path and query. A direct visit can contact the original site before the script runs. Use trusted hosts and avoid redirecting sensitive links.

[View the userscript](frontend-redirect.user.js) · [MIT License](LICENSE)
