# Tennis-Track (Racquetback)

A free tennis scoring and tournament app for local clubs. Keep score courtside, run a knockout
tournament from draw to champion, and keep a club leaderboard, all from a phone.

**Live app:** https://tennis-track.vercel.app

It was built to help a local lawn tennis club track scores, competitions and rankings. The app itself
is called Racquetback.

## Features

- **Live scoring:** 1 set, best of 3, best of 5 or a super tie-break, with undo, server tracking and
  break, set and match point callouts.
- **Match stats:** serve and return points, break points, longest streak and duration, shareable as an
  image.
- **Tournaments:** knockout draws for up to 64 players, with seeding, byes and a random draw.
- **Live bracket links:** spectators follow a tournament from a read-only link, with no account.
- **Leaderboard:** a podium, player profiles and ranking points based on ATP 250 events.
- **Installable and offline:** add it to a home screen and keep scoring without a connection.
- **Profiles and backups:** several people can share a device, and data can be exported and imported.

### Ranking points

| Champion | Finalist | Semifinalist | Quarterfinalist | Earlier rounds |
| --- | --- | --- | --- | --- |
| 250 | 150 | 90 | 45 | 20 |

## Run it locally

The app is plain HTML, CSS and JavaScript, with no build step. With Python 3 installed:

```bash
git clone https://github.com/Human-Miracle/Tennis-Track.git
cd Tennis-Track/V3
python3 -m http.server 8000
```

Then open http://localhost:8000. Everything works except live bracket links, which need the API below.
Without it, the app offers a snapshot link instead.

## Deploy your own

1. Fork this repository and import it into [Vercel](https://vercel.com). `vercel.json` handles the
   routing.
2. For live bracket links, connect an Upstash Redis database from the Vercel Marketplace, then redeploy.

The API reads these environment variables, which the integration sets:

| Variable | Alternative name |
| --- | --- |
| `KV_REST_API_URL` | `UPSTASH_REDIS_REST_URL` |
| `KV_REST_API_TOKEN` | `UPSTASH_REDIS_REST_TOKEN` |

## Your data

Matches, tournaments and rankings are stored in the browser on your device. Export a backup before
clearing browser data or changing phones.

A bracket goes to the server only when you share it with a live link. Anyone with the link can view it,
but only the organiser's device can change it. Shared brackets expire after 90 days without an update,
and you can stop sharing at any time.

## Project layout

| Path | Contents |
| --- | --- |
| `V3/` | The current app |
| `V3/script.js` | Live scoring, match stats and app setup |
| `V3/tournament.js` | Draws, brackets and sharing |
| `V3/leaderboard.js` | Rankings and player profiles |
| `V3/storage.js` | Profiles, saved data and backups |
| `V3/sw.js` | Offline support |
| `api/bracket.js` | Live bracket links |
| `V1/`, `V2/` | Earlier versions, kept for reference |

## Contributing

Bug reports and ideas are welcome in
[Issues](https://github.com/Human-Miracle/Tennis-Track/issues), and so are pull requests. Work in `V3/`.
If you change a script or stylesheet, update its `?v=` number in both `V3/index.html` and `V3/sw.js`,
and the `CACHE` name in `V3/sw.js`, so installed apps pick up the change.

## Licence

[MIT](LICENSE)
