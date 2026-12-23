# Frontend Redirect

**Choose where links open, service by service.**

Frontend Redirect is a userscript that sends sites like Instagram, TikTok, and Medium to lighter, privacy-respecting alternative frontends instead of the originals. Reddit opens directly by default in v1.7.0 because of reported SafeReddit downtime. To redirect Reddit, choose a trusted destination in the menu.

## Install

1. Install a userscript manager for your browser, such as [Tampermonkey](https://www.tampermonkey.net/) or Violentmonkey.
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
| Reddit | Direct by default. Select a Redlib instance or custom host to redirect. |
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

## Settings

On any ordinary webpage, open Tampermonkey and select **Frontend Redirect: Reddit destination** or **Frontend Redirect: Configure services**.

- Choose **Direct (no redirect)** to use the original website.
- Pick a listed frontend or **Custom HTTPS site…** and enter a hostname such as `example.org` or an HTTPS origin such as `https://example.org/`. The site must support the corresponding frontend routes.
- Changes save immediately. Reload existing pages to refresh their links. If you are stuck on a failed frontend, open the original URL again after changing the setting.

The **Instance settings** menu also lets you reset individual services. Existing custom hosts and opt-outs are preserved. Previously saved SafeReddit destinations switch to Direct until you explicitly select a destination again.

## Good to know

- The frontends are public instances run by volunteers. They are directory-listed, not guaranteed — if one is down, pick a fallback in settings or turn that site off.
- Direct navigation may contact the original site before the userscript runs. A frontend can see your connection and the requested path and query. Filters are best-effort. Avoid using redirects for sensitive links.
- Frontends can change or shut down over time; instance choices are updated in new versions of the script.

## License

MIT
