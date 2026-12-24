# Fixora website

The public website for the Fixora app: home page, Privacy Policy, Terms of Use and the account-deletion page
(needed by the SMS provider's sender check and by Google Play).

Plain HTML and CSS: no build step, no scripts, no cookies, no tracking. Hosted on Vercel as static files
(`vercel.json` turns on clean URLs, so `/privacy` serves `privacy.html`). Colours follow the app's palette;
light and dark follow the visitor's system setting.

- Contact address shown on every page: fixoraapp.support@gmail.com
- The privacy policy was checked against the app and backend on 24/12/2026. When the app starts collecting
  something new or uses a new outside service, update `privacy.html` the same day.
- Preview locally and check every page against the site map: see `D:\kano\Fixora\tools\website-tapmap\README.md`.
