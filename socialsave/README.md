# SocialSave

Personal-use social media link resolver frontend for GitHub Pages.

## Current status
- Dark responsive UI, mobile/iPad friendly.
- Detects public links from Xiaohongshu, Instagram, X, and Threads.
- Includes a configurable Cobalt-compatible API endpoint, saved only in the current browser.
- Requests the highest available video quality and exposes returned media/tunnel links.
- No login, analytics, database, or server-side storage.

## Important API setup
This static frontend does not itself extract media. It requires a Cobalt-compatible API instance that you own or have explicit permission to use. The official hosted API is protected and is not intended for third-party projects without permission. See:
- https://github.com/imputnet/cobalt/blob/main/docs/api.md
- https://github.com/imputnet/cobalt/blob/main/docs/run-an-instance.md

Cobalt support varies by platform and version. Do not assume Xiaohongshu or Threads are supported by every instance. Unsupported links will return an error; platform-specific adapters may be added in a later phase.

## Deploy
GitHub Pages serves this folder at:
https://vtlcv.github.io/socialsave/

No build step is required. Commit the files to the repository's `main` branch. Allow a few minutes for Pages to publish.

## Privacy and rights
The pasted URL is sent directly from the browser to the API endpoint configured by the user. The endpoint operator may see the URL and request metadata. Only download public content you own or are authorized to save. This project does not bypass private-account access controls or DRM.
