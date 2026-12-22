# unreleased.world for Meld

A plugin that adds [unreleased.world](https://www.unreleased.world) to Meld.

- A **New leaks** row on Home, read from the site's public RSS feed, with a filter by artist.
- **Sign in** opens the site in a window inside the app.
- **Play** looks for a leak on YouTube and plays it in Meld, with the title, artist and era from unreleased.world. Matches can be wrong.
- Tapping a leak opens its page on the site, where it plays too.

Songs played on the site's page stop when its window is closed. The plugin takes no audio from the site. On Android, "Continue with Google" may be refused, because Google blocks some sign-ins inside apps.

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
| `feeds` | Up to 5 RSS feeds. Each is a row on Home, with a `title`, a `url` and an optional `page` that the title opens. `play`: `"youtube"` adds a play button that finds an item on YouTube by its title and category (the artist). `album` is which part of the description is the album, split at " · " and counted from 0 |

Meld checks the repository for changes at most once an hour, so a push reaches everyone who added the plugin. A change of `site` to another website is not taken until the plugin is added again.

Every address must be `https` and on the same site as `site`. A plugin is only data: Meld runs no code from it.

## License

GPL-3.0. Not affiliated with unreleased.world or Meld.
