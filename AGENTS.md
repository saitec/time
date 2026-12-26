# For agents

**Don't fix anything here.** These are built files. The source is [saitec/racing-sim](https://github.com/saitec/racing-sim), and the next build overwrites whatever you change.

## To change the site

In a clean checkout of `racing-sim`:

```bash
TIME_DOMAIN=time.5aitec.com npm run build:time
```

That writes `dist/`. Copy it over this repo.

## Keep these, the build doesn't make them

`README.md`, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `THIRD-PARTY.md`, `LICENSE.md` and `docs/`. **Don't empty the folder first.**

## Rules

1. time.5aitec.com is served by another host, not by GitHub Pages. How it picks up a new version isn't written down, so ask Sai. This repo has no `CNAME` file today. The build may make one: check with Sai before you commit it.
2. Keep `.nojekyll`.
3. Never make a test booking. It lands in Sai's real calendar.
4. The share card is `time/og.jpg`. If the title changes, look at the card too.

## Done means

On both https://time.5aitec.com and https://saitec.github.io/time/ the page opens by the clock, the pane shows real slots, and it works on a phone. A push to `main` updates the GitHub Pages copy in a minute or two, and only that one for sure.
