# DENOVO-app-releases

App releases for Denovo apps (Android APKs and desktop installers), published as GitHub Release assets.
Nothing is committed here except this file.

Every app has its own tag prefix, because the repo is shared. Link the **exact tag**, never
`releases/latest/download/...` ("latest" is repo-wide, so another app's release would take over the link),
and create releases with `--latest=false`.

| App | Tag | Asset |
|---|---|---|
| Matuqa | `matuqa-v<version>` | `matuqa-<version>.apk` |
| DNK Institute+ | `dnk-plus-v<version>` | `dnk-plus-<version>.apk` |
| Tiqnet | `tiqnet-v<version>` | see the release |
| Paidae Desktop | `paidae-desktop-v<version>` | see the release |
| Kai IQ | `kai-iq-v<version>` | `kai-iq-<version>.apk` |

Direct link: `https://github.com/tendai47/DENOVO-app-releases/releases/download/<tag>/<asset>`

Kai IQ and Matuqa read this repo's releases themselves: publishing a release is all a new version needs
(their websites' download links and the apps' update prompts pick it up).
