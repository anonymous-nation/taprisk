# TapRisk — PIN Privacy Checker

TapRisk shows how much hand movement a video of someone unlocking a phone
exposes, even when the screen itself is hidden. It is an awareness tool:
upload a video of **your own** hand unlocking **your own** phone and see the
movement trajectory, a heatmap, estimated tap moments, and an exposure score.

Live site: https://taprisk.vercel.app

## What it does

- Analyses the video **locally in the browser** (Canvas frame differencing).
  The file is never uploaded, sent to a server, or saved.
- Draws the path of the moving hand, accumulates a movement heatmap, and
  estimates tap moments from where bursts of movement stop.
- Shows movement intensity over time and a heuristic exposure score with
  practical safety tips.
- Steps through the video frame by frame at fixed intervals, so the same
  video gives the same result every time, and offers a downloadable PNG
  result card that contains the score only.

## What it deliberately does not do

- It does **not** guess, read, or reveal any PIN or password.
- It has no feature for extracting anyone's password from a video.
- It does not upload, store, or share your video.

The score is a heuristic estimate of how visible the movement is. It is not
a measurement of whether a PIN can be recovered.

## Tech

Static site: a single `index.html` with inline CSS/JS, no backend, no API
keys, no build step. Deployed on Vercel; the Vercel project is not yet
Git-linked, so deploys are pushed with the Vercel deployment API.

## Files

- `index.html` — the whole app (UI, motion analysis, share card, FAQ)
- `favicon.svg`, `og.svg` — icon and social share image
- `robots.txt`, `sitemap.xml` — SEO basics
- `vercel.json` — clean URLs and basic security headers
