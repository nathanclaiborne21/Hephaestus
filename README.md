# Hephaestus

The build space of [Corenna.dev](https://corenna.dev) for URL to Android.

Status: being built. It turns a published web app's address (on lovable.app, netlify.app, vercel.app or pages.dev) into a signed Android app, with no GitHub account needed by the app's owner.

How it works:

- Builds run on GitHub Actions in this repo. Its logs are public, so each build masks the app's address, name and id.
- No signing key is kept here. Each build asks Corenna for its own app's key while it runs, and the finished app goes to Corenna only, never to this repo or its runs.
- The workflow in `.github/workflows` is written by Corenna before each build, so changes made to it here are replaced.

Until this is live, Corenna builds apps from your GitHub repo: https://corenna.dev
