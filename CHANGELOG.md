# Changelog

## 0.3.0 — 2026-12-18

- **The manifest uses telar's `[vistas]`.** The app is `[vistas.apps]` and the daily result `[vistas.dia]`, and
  `bin/nino34 pagina` reads it with `telar vista nino34 --aparece dia` instead of `telar resultado`. It needs the telar
  that reads `[vistas]` (the release after 0.18.0); an older one no longer sees the app.

## 0.2.0 — 2026-10-30

- **An app, not a dashboard tab.** The manifest declares `[app]` instead of `[pestana]`: Niño 3.4 opens in the
  panel from the apps. A `bloque:nino34` left in `[dashboard] orden` can go.

## 0.1.0 — 2026-10-21

- The tab, the scheduled download and the daily result, as a telar module in its own repository. It used to
  live as a folder inside another repository, declared by hand in each machine's configuration.
