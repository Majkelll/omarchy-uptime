# Changelog

## 1.0.1 - 2026-12-07

- Qualify every palette reference as `Commons.Color.*` (with
  `import qs.Commons as Commons`). Qt 6.12, shipped with Omarchy 4.5 / 4.6+,
  adds its own `QtQuick.Color` type that shadows a bare `Color`, so the
  unqualified references could resolve to the wrong object. No behaviour
  change on older Omarchy.

## 1.0.0 - 2026-08-28

- First release: watch a list of sites from the Omarchy bar, with an optional
  health check path per site and its own check interval per site.
- Edit mode per site behind the pencil button (or `e`): name, address, path,
  interval, timeout, expected status, failure threshold, and paused state, with
  Save and Cancel and nothing written until you save.
- Desktop notification when a site goes down and when it comes back; clicking
  either opens the site. A site is only down after a configurable number of
  consecutive failures, so one flaky check never alerts.
- Outage history per site, hidden until the row is clicked: when it started,
  how long it lasted, and what the failure was.
- Bar icon (a pulse) stays quiet while everything answers and turns urgent when
  it does not; it can be hidden entirely until something breaks.
- The header leads with how many sites are up, and every row names what each
  of its numbers is: `Up 5m | replied in 200 ms | updated 16:03:47`. The last
  part is the wall-clock time of the request rather than an age, so it stays
  true however long the popup sits open.
- A play/pause control stops every check at once, persisted across restarts;
  the bar icon becomes a pause mark so a stopped plugin never reads as a
  healthy one.
- Checks run in one background service rather than once per monitor.
- The machine's own connectivity is probed before any site is, the same way
  `omarchy-network-status` does it. When the connection is down the round is
  discarded whole: nothing recorded, nobody alerted, no timestamps moved, and
  the popup says so. A site that answered overrules the probe, so a network
  that drops ICMP still works.
  Offline is its own state rather than a silence: the bar icon turns the
  theme's orange, the popup carries a banner saying there is no connection and
  why, and the summary is labelled as the last known state rather than the
  current one.
- Tests run in GitHub Actions, including the check script against a local
  server.
