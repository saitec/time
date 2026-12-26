# Changing something

The files here are made by a computer. The real source is [saitec/racing-sim](https://github.com/saitec/racing-sim).

| I want to | Go to |
|---|---|
| Change the calendar, the city or the topics | `sources/data/time.js` in racing-sim |
| Change how the pane looks | `sources/` in racing-sim |
| Fix this README | The pencil, right here |

## Putting a new version up

1. In racing-sim, get to a clean, up-to-date `main`.
2. Build it:

```bash
TIME_DOMAIN=time.5aitec.com npm run build:time
```

3. Copy what's in `dist/` over this repo. Don't delete the guides, `LICENSE.md` or `docs/`.
4. Open it before you push:

```bash
python3 -m http.server 8000
```

5. Push. The GitHub Pages copy updates in a minute or two. time.5aitec.com lives on another host, so open it too and ask Sai if it's still the old one.

## If a bad version goes live

`git revert <commit>` and push. The old version comes back the same way the bad one arrived.

## You see this, do that

| You see | Do |
|---|---|
| Your fix disappeared | It was made here. Make it in racing-sim |
| No slots in the pane | Check the calendar link in `time.js`, and that Sai has free time |
| The old page | Reload without the cache |

Please don't book a slot to test it. Sai will turn up.
