# LOL_AI Draft Assistant

A personal, non-commercial research project that trains an AI model to
recommend champion bans and picks during the League of Legends draft
(ban/pick) phase.

## What it does

- Collects ranked match data (champion picks, bans, roles, match results)
  through the Riot Games API.
- Combines it with static game data from Data Dragon (champions, patches).
- Trains a draft model offline (supervised learning + AlphaZero-style
  self-play) that suggests the next ban or pick for a given draft state.

## Riot API usage

| API | Purpose |
|-----|---------|
| MATCH-V5 | Match IDs and match details (picks, bans, results) |
| LEAGUE-V4 | Finding ranked players to sample matches from |
| SUMMONER-V4 / ACCOUNT-V1 | Resolving player identifiers (PUUID) |

- All requests respect the published rate limits.
- Collected data is stored locally, used only for model training, and is
  not shared, sold, or published.
- No player is identified or ranked publicly.

## Status

- Personal use only. There is no public website or service.
- The training code is kept in a private repository; this repository
  describes the project.

## Notes

LOL_AI Draft Assistant isn't endorsed by Riot Games and doesn't reflect the
views or opinions of Riot Games or anyone officially involved in producing
or managing Riot Games properties. Riot Games, and all associated
properties are trademarks or registered trademarks of Riot Games, Inc.
