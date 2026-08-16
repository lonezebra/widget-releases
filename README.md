# Widget Releases

Update feeds and signed downloads for lonezebra's macOS widgets.

This repository is public **only** so that update clients can reach it. Sparkle
fetches an appcast anonymously, and release assets on a private repository
return 404 to unauthenticated requests — so the feeds and binaries live here
while each widget's source stays in its own repository.

## Layout

One directory per app, each holding that app's Sparkle appcast:

| App | Feed |
| --- | --- |
| Claude Usage | [`claude-usage/appcast.xml`](claude-usage/appcast.xml) |

The `.zip` for each version is attached to a **GitHub release in this
repository**, tagged `<app>-v<version>` (e.g. `claude-usage-v3.2.1`), and the
appcast's `enclosure` points at it.

Appcasts are served from stable `raw.githubusercontent.com` paths rather than
the `releases/latest/download/` redirect. That redirect resolves to a single
"latest" release per repository, which breaks as soon as a second app shares
one — the newest release of *any* app would start answering *every* app's feed
request.

## Verifying a download

Every build is signed with an Apple Developer ID and notarized by Apple, and
every appcast entry carries an EdDSA signature that Sparkle checks against a
public key baked into the app. Both must pass before an update installs, so a
tampered download fails even if this repository were compromised.

To check one yourself:

```sh
codesign --verify --deep --strict --verbose=2 ClaudeUsage.app
xcrun stapler validate ClaudeUsage.app
spctl --assess --type execute --verbose=2 ClaudeUsage.app
```

`spctl` should report `source=Notarized Developer ID`.

## Building instead

You do not have to trust these binaries. Each widget can be built from source;
a self-built copy is signed with your own team and will decline these updates
by design, because the Developer ID will not match.
