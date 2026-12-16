# Asking for tips: the ruleset

The one place that says how JRVS.works projects ask for money. Every site,
bot and repo follows it; dev.kith.town's kit (`@kithtown/ui`'s
`st-tip-jar` and `st-footer`) is the reference implementation.

## Where the money goes

| Who's asked | Where | Address |
| --- | --- | --- |
| Players, GMs, anyone using a site | Ko-fi | https://ko-fi.com/C3Z82382ZC |
| Developers using the code | GitHub Sponsors | https://github.com/sponsors/alxjrvs |

- Ko-fi is the tip jar. One-off tips cost nothing on Ko-fi's free plan
  (PayPal or Stripe still take their ~3% + 30¢), and a supporter needs no
  account. Monthly support exists (5%) but is never pushed.
- GitHub Sponsors is only for developers: shown on public repos (through
  `.github/FUNDING.yml`) and randsum.dev, never to players, since it needs
  a GitHub account.
- A change of address happens here first, then in the kit's `TIP_JAR_HREF`
  (one release reaches every site), then in each `FUNDING.yml`.

## Where we ask

1. **Every site footer**: a small "Tip jar" link (mug icon + words) at the
   start of the stamps row, in the footer's own ink. It adds no height:
   it sits on a row that already exists, no taller than a link.
2. **About pages**, where a site has one (salvageunion.io and duality.town
   today): one short block with one button, in the site's own look. The
   words are below. A site without an about page doesn't grow one for this.
3. **alxjrvs.com's projects section** (jrvs.works redirects there): one
   line and the two buttons. It's edited in the site's CMS, by hand.
4. **Discord bots**: one line at the end of the help/about reply, where a
   bot has one (RANDSUM's `/help`). Roll cards never carry it.
5. **Public GitHub repos**: `.github/FUNDING.yml` (`github: alxjrvs` and
   `ko_fi: C3Z82382ZC`), which lights up GitHub's Sponsor button.

## Where we never ask

- Builders, character sheets, live play, the Discord Activity, Vellum's
  OBS overlay, roll cards, emails, sign-in pages, Kith.town's dashboard.
- Anywhere someone is in the middle of a game or a task.

## How we never ask

- No pop-ups, modals, banners, toasts, interstitials or overlays.
- No nudges by usage ("you've built 10 characters"), time or countdowns.
- No guilt, no fake scarcity, no "free for now", no goal bars.
- Nothing gated: a tip unlocks no feature, badge, role, colour or
  priority. Everyone gets the same thing.
- No Ko-fi (or any) script or tracking pixel: a plain link, so no CSP
  change and nothing loads until someone clicks.
- Asked once per place. Never twice on one screen, apart from a footer
  link on a page that is itself about supporting.

## The words

In Jrvs's voice: casual, wry, honest. Facts never bend for a joke.

- **Footer link**: `Tip jar`
- **About-page block**, heading `Keeping the lights on`:
  > Everything here is free, and it's staying that way: no ads, no
  > paywall, no "premium tier." I build it because my own table needs it.
  > If it saved your session, you can toss a few bucks in the tip jar. If
  > not, genuinely no hard feelings.

  Button: `Tip jar on Ko-fi`
- **alxjrvs.com projects**:
  > All of these tools are free. If one of them made your game night
  > better, the tip jar's right here.

  Buttons: `Tip jar on Ko-fi`, `GitHub Sponsors`
- **Bot help reply**:
  > Free forever. If the bot's earned its keep, there's a tip jar.

  (`tip jar` links to Ko-fi.)

A site may keep words it already has (salvageunion.io's support block) as
long as they follow the rules above.

## Thank-yous

Thank supporters in private (Ko-fi's own thank-you message) or, with
their OK, in a site's Special Thanks. Never list who hasn't tipped, and
never show amounts.
