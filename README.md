# Frontend Redirect

**Browse popular sites through privacy-friendly frontends — automatically.**

Frontend Redirect is a userscript that sends sites like Reddit, Instagram, TikTok, and Medium to lighter, privacy-respecting alternative frontends instead of the originals. No account, no sign-up — install it once and links just open in the frontend.

## Install

1. Install a userscript manager for your browser, such as [Tampermonkey](https://www.tampermonkey.net/) or Violentmonkey.
2. Click the install link:

   **[Install Frontend Redirect](https://raw.githubusercontent.com/your1fry1malce/frontend-redirect/main/frontend-redirect.user.js)**

3. Your userscript manager will show an install screen — click **Install**.

That's it. The script updates itself automatically whenever a new version is published here.

## What it does

- **Redirects supported sites** to a privacy frontend when you open them or click a link to them.
- **Rewrites links on other pages**, so clicking a Reddit link in a search result takes you straight to the frontend.
- **Stays out of the way of logins** — sign-in, account, settings, and checkout pages always stay on the real site, and links carrying login tokens are never redirected.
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

## Settings

Open the Tampermonkey menu and choose **Frontend Redirect: Configure services**. For each site you can:

- Turn the redirect **on or off**
- Pick a **fallback instance** from a preset list (Reddit, Instagram, Twitch, Quora, Stack Overflow, Tumblr)
- Enter a **custom instance** of your own
- **Reset** a site back to its defaults

Your settings are saved and kept between updates.

## Good to know

- The frontends are public instances run by volunteers. They are directory-listed, not guaranteed — if one is down, pick a fallback in settings or turn that site off.
- The script never redirects login, sign-up, account, checkout, or age-verification pages, and never forwards links that contain session tokens or credentials.
- Frontends can change or shut down over time; instance choices are updated in new versions of the script.

## License

MIT
