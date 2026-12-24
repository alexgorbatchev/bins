Release packages for apps that update themselves. The apps' source code lives elsewhere.

# Layout

| Location | Contents |
| :--- | :--- |
| `<app>/update.json` on `main` | The newest release of one app. Installed copies read it when they check for updates. |
| Releases tagged `<app>-v<version>` | The packages of that version |

Each app has its own folder and its own tags, so apps are released independently. GitHub's "latest" release can belong to any of them, so nothing should link to it.

# Publishing

1. Create the release `<app>-v<version>` and attach its packages. Never replace a published package.
2. Check that the packages download.
3. Commit the new `<app>/update.json`. This is the step that offers the update to installed copies.

This repository is public. Encrypt any package that contains private addresses or credentials, along with any patch made from it, before uploading. Never upload keys, or a build that contains one. Release notes in `update.json` are always readable.
