# unreleased.world for Meld

A plugin that adds [unreleased.world](https://www.unreleased.world) to Meld.

- A **New leaks** row on Home, read from the site's public RSS feed, with a filter by artist.
- **Sign in** opens the site in a window inside the app.
- A leak opens its page on the site in that window, where it plays.

Songs play on the site's own page, not in Meld's player, and stop when the window is closed. On Android, "Continue with Google" may be refused, because Google blocks some sign-ins inside apps.

> [!WARNING]
> **Early test version.** It is meant for trying out plugins in the Android app. Everything else is **untested**, including Meld on Windows, macOS, Linux and iOS.

## Install

This needs a build of Meld with plugin support. The official Meld releases do not have it.

1. In Meld, open **Integrations → Plugins**.
2. Paste `https://github.com/mujuryoku/meld-unreleased` and choose **Add**.

## Make your own plugin

Put a `meld-plugin.json` like [this one](meld-plugin.json) at the top of a public GitHub repository, and share the repository's link.

| Field | Meaning |
| --- | --- |
| `meldPlugin` | The format's version, `1` |
| `name` | The plugin's name, up to 60 characters |
| `description` | Optional, up to 200 characters |
| `site` | The website the plugin is for |
| `signIn` | Optional: the page to sign in on. Shows a **Sign in** button |
| `feeds` | Up to 5 RSS feeds. Each is a row on Home, with a `title`, a `url` and an optional `page` that the title opens |

Every address must be `https` and on the same site as `site`. A plugin is only data: Meld runs no code from it.

## License

GPL-3.0. Not affiliated with unreleased.world or Meld.
