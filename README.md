# Undervisited Radar v2

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![Reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ayangg88/undervisited-radar-v2/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

This offline Python program ranks eligible Roblox games using robust growth, required daily visits, favorites share, session length, and launch age. Platform drift identifies the week kind; three calibrated shallow tree ensembles estimate breakout probabilities, and an expected-score pick-count optimizer chooses a short quiet-week list, up to eight normal-week picks, or ten viral-week picks, abstaining in no-breakout weeks. Run `python3 -P -s main.py`: it reads `/input/<id>.in` and writes `/output/<id>.out`, with no dependencies or network access.

## How it picks

It predicts which games below 25,000 visits will reach 100,000 within 30 days, favoring correct picks near the top for rank-weighted checker credit.
Credit is divided by the rank-weight sum through the larger of the list length and the actual breakout count capped at ten; an empty list gets full credit only with no breakouts.
Median traffic drift among established games and all games identifies the week kind; growth, headroom against the required daily rate, favorites share, session length, launch age, spikes, and consistency describe each game.
Three bootstrap ensembles of shallow Newton-boosted trees estimate chances, with out-of-bag calibration; expected checker score chooses up to four quiet-week or eight normal-week picks, viral weeks fill up to ten, and no-breakout weeks abstain.
The standard-library-only program is deterministic: `/input/<id>.in` snapshots become `/output/<id>.out` rankings.

Repository: https://github.com/ayangg88/undervisited-radar-v2

make.fun referral code: **ye9vf8mj**.
