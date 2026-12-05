# Gamer Age Quiz

Pick the games you've played and get your "gamer age." An English take on the [gamerbio.me age quiz](https://gamerbio.me/age-quiz).

- 10 rounds of 9 games. Each round is chosen adaptively (Bayesian, max expected information gain) to narrow down your age.
- 1,527 games with an English release, from every region, pulled from [IGDB](https://www.igdb.com). Popularity is scored against games from the same era, so older titles aren't buried.
- Static site: `index.html` + `games.json`. Covers load from IGDB's image CDN.

Game data and cover art courtesy of IGDB.com.
