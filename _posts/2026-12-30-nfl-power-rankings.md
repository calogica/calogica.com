---
title:  "Bayesian NFL Power Rankings with brms"
date:   2026-12-30 8:00AM
excerpt: "In this post, we'll build our own NFL power rankings with a Bayesian multilevel model, and find out how much a single loss should change our minds about a team."
categories: [r, brms]
toc: true
toc_label: "What we'll cover"
toc_icon: "football-ball"
toc_sticky: true
---

{: .notice--info}
In this post, we'll build our own **NFL Power Rankings** using Bayesian Modeling and brms. We'll estimate how good each team is from the scores of its games, look at how certain we can be about the order, and test how well our ratings predict games they haven't seen.
This is part of a series of posts (and [accompanying notebooks](https://github.com/csherther/nfl-analysis)) on exploring NFL stats using a variety of analytics techniques.

## What are Power Rankings?

![The Buffalo Bills' offense lines up against the Tampa Bay Buccaneers](/assets/images/nfl-bills-offense.jpg)

*The Buffalo Bills, one of the top teams in our rankings, on offense against the Tampa Bay Buccaneers in November 2025. Photo by [WuTang94](https://commons.wikimedia.org/wiki/File:Bills-offense-vs-Bucs-2025.jpg), CC0.*

The NFL standings tell us how many games each team has won, but not how strong its opponents were, or whether it won by 1 point or by 30. **Power rankings** try to answer a different question: how good is each team *right now*?

Most of the popular ones are published every week during the season, and are based on the opinion of a writer, or a panel of writers:

- [NFL.com](https://www.nfl.com/news/nfl-power-rankings-week-17-2026-nfl-season)
- [FOX Sports](https://www.foxsports.com/stories/nfl/2026-nfl-power-rankings-week-17)
- [Bleacher Report](https://bleacherreport.com/articles/25549864-br-experts-week-17-nfl-power-rankings)
- [ClutchPoints](https://clutchpoints.com/nfl/nfl-stories/clutchpoints-nfl-power-rankings-week-17-two-horse-race-nfc-north-title)

Others are calculated from data:

- [ESPN's Football Power Index](https://www.espn.com/nfl/fpi) (FPI) rates each team in points above or below an average team
- [nfelo](https://www.nfeloapp.com/nfl-power-ratings/) builds on Elo ratings, which were originally developed for chess
- [Inpredictable](https://stats.inpredictable.com/rankings/nfl.php) works out ratings from the betting markets

In Week 16 of the 2026 season, the San Francisco 49ers, who had only lost one game until then, lost 20-9 to the Kansas City Chiefs. In the NFL.com rankings, they went from 1st to 3rd place that week. Later in this post, we'll use our model to see how far they should have dropped after that loss.

## Our Approach

We'll give each team a rating in points, so that a team with a rating of 5 is expected to beat an average team by 5 points at a neutral site. The ratings come from a Bayesian **multilevel model** of point margins:

- **Each game:** the expected margin is the difference between the two teams' ratings, plus home advantage. The actual margin varies around it by chance.
- **Each rating has two parts:** a long-run part, which is the same for a team in all seasons, and a season part, which starts from zero every year. A team that is usually good is thus expected to be good again, until this season's games tell us otherwise.
- **Partial pooling:** both parts are pulled towards zero, i.e. the average team, and more strongly so when we have few games to go by.

This is similar to the model that Glickman and Stern developed in 1998 for NFL scores[^glickman-stern]. Theirs also lets a team's strength change from week to week, while ours assumes that it stays the same during a season.

Our first model only uses final scores, home field and the schedule. It doesn't know about injuries, trades or win-loss records. Once we've seen how well that works, we'll also [add the starting quarterbacks](#adding-the-quarterback).

{: .notice--info}
The code for this post is in the [R Markdown file](https://github.com/csherther/nfl-analysis/blob/master/04_nfl_power_rankings_brms.Rmd) in the Github repo accompanying this series, [https://github.com/csherther/nfl-analysis](https://github.com/csherther/nfl-analysis). We'll only show the most important parts here.

## Getting NFL Game Data

We'll use all regular season games since 2016 from nflverse[^nflverse], up to and including Week 16 of 2026:

``` r
library(tidyverse)
library(brms)
library(tidybayes)

options(mc.cores = 4)
theme_set(theme_minimal(base_size = 12))
SEED <- 42
SEASONS <- 2016:2026

# The rankings use games up to and including this week
AS_OF_SEASON <- 2026
AS_OF_WEEK <- 16

# Use one name per franchise for the teams that moved
moved <- c(OAK = "LV", SD = "LAC", STL = "LA")

schedule <- nflreadr::load_schedules(SEASONS) |>
  as_tibble() |>
  filter(game_type == "REG",
         season < AS_OF_SEASON | (season == AS_OF_SEASON & week <= AS_OF_WEEK + 1)) |>
  mutate(across(c(home_team, away_team), function(x) coalesce(unname(moved[x]), x)),
         # 1 if the home team really plays at home, 0 at a neutral site
         at_home = as.integer(location == "Home")) |>
  select(game_id, season, week, gameday, home_team, away_team, home_score, away_score,
         margin = result, spread = spread_line, at_home) |>
  arrange(season, week, game_id)
```

After setting aside the games of Week 17, which we'll predict at the end, this leaves us with 2,879 games. For this post, we'll use these definitions:

- The **margin** is the home team's score minus the away team's score, so it's positive when the home team wins.
- The **spread** is the margin that the betting market expected. We'll only use it as a benchmark for our predictions, and never as an input to the ratings.

Let's take a look at how the margins are distributed:

``` r
ggplot(games, aes(margin)) +
  geom_histogram(binwidth = 1, fill = "steelblue") +
  geom_vline(xintercept = 0, linetype = "dashed", color = "grey50") +
  labs(title = "Point margins in regular season games, 2016 to 2026",
       subtitle = "Positive: home team won", x = "Home score minus away score", y = "Games")
```

![NFL Point Margins](/assets/plots/r-nfl-power-rankings/margins-1.png)

Margins of 3 and 7 points are the most common, since most scores are field goals and touchdowns. Together, they make up 23% of all games. We'll use a Normal distribution for our models, which can't reproduce these spikes. Since our ratings only depend on the average margin, that's a reasonable approximation, but we'll check it against actual results below.

## Model Building

In math terms, our model looks like this:

$$
\begin{aligned}
margin_i &\sim Normal(\mu_i,\ \sigma) \\
\mu_i &= \alpha \cdot home_i + r_{home[i]} - r_{away[i]} \\
r &\sim Normal(0, \tau)
\end{aligned}
$$

Here, $\alpha$ is the home advantage, $\sigma$ is how much single games vary around the expected margin, and $\tau$ is how much teams differ from each other.

We'll compare four versions: home advantage only, one rating per team for all seasons, a separate rating for each team in each season, and both combined. In the combined version, a team's rating is the sum of its long-run part and its season part.

``` r
model_data <- games |>
  mutate(home_season = paste(home_team, season), away_season = paste(away_team, season),
         plus = 1, minus = -1)

base_priors <- c(prior(normal(2, 2), class = b), prior(normal(13, 3), class = sigma))
group_priors <- c(base_priors, prior(normal(0, 6), class = sd))

fit_model <- function(formula, priors, data = model_data) {
  brm(formula, data = data, family = gaussian(), prior = priors,
      chains = 4, iter = 3500, warmup = 1000, seed = SEED, refresh = 0, silent = 2)
}

# mm() is the multi-membership term from brms, for rows that belong to more than one
# group. Each game has two teams, so it adds the home team's rating times 1 and the
# away team's rating times -1
team_formula <- margin ~ 0 + at_home +
  (1 | mm(home_team, away_team, weights = cbind(plus, minus), scale = FALSE))

team_season_formula <- margin ~ 0 + at_home +
  (1 | mm(home_season, away_season, weights = cbind(plus, minus), scale = FALSE))

both_formula <- margin ~ 0 + at_home +
  (1 | mm(home_team, away_team, weights = cbind(plus, minus), scale = FALSE)) +
  (1 | mm(home_season, away_season, weights = cbind(plus, minus), scale = FALSE))

fits <- list(
  home_only   = fit_model(margin ~ 0 + at_home, base_priors),
  team        = fit_model(team_formula, group_priors),
  team_season = fit_model(team_season_formula, group_priors),
  both        = fit_model(both_formula, group_priors)
)
```

All four models sample well, with no divergences and a maximum $\hat{R}$ of 1.003.

### Model Comparison
{: .no_toc}

Let's see how our models rank using leave-one-out cross-validation[^waic-loo], or LOO, where higher values of `elpd` are better:

``` r
fits <- map(fits, function(f) add_criterion(f, "loo"))
print(loo_compare(map(fits, function(f) f$criteria$loo)), simplify = FALSE)
```

| `model` | `elpd_diff` | `se_diff` | `elpd_loo` | `se_elpd_loo` |
|:---|---:|---:|---:|---:|
| both | 0.0 | 0.0 | -11422.0 | 40.3 |
| team_season | -9.3 | 4.5 | -11431.3 | 40.1 |
| team | -171.9 | 18.4 | -11593.9 | 40.6 |
| home_only | -293.0 | 23.3 | -11715.0 | 39.8 |

We see that knowing the teams helps a lot, and that knowing them season by season helps even more. The combined model comes out on top, by about two standard errors, so that's the one we'll use for our rankings.

### Inference
{: .no_toc}

Here are the parameters of the combined model, in points:

| `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|---:|---:|---:|---:|
| home advantage | 1.72 | 0.23 | 1.28 | 2.16 |
| sd between team seasons | 4.19 | 0.25 | 3.73 | 4.68 |
| sd between teams | 2.85 | 0.49 | 2.03 | 3.90 |
| sd of a single game | 12.26 | 0.17 | 11.94 | 12.59 |

Playing at home is worth about 1.7 points. We also notice that the season parts vary more than the long-run parts, which makes sense, since rosters and coaches change and few teams stay good or bad for eleven years.

However, the largest number by far is the last one. Even when we know how good both teams are, the margin of a single game still varies with a standard deviation of about 12 points. This is more than twice as large as the differences between teams, so any one game can only tell us so much.

## A First Set of Rankings

To rank our teams, we'll take their ratings in each posterior draw and subtract the average over all 32 teams, so that 0 is an average team. We can also rank the teams *within* each draw, which gives us a range of plausible ranks for each team, as well as the chance that it's the best team in the league.

``` r
teams <- sort(unique(games$home_team))

# To get a team's own rating, we "predict" a game at a neutral site in which
# only that team counts: its weight is 1 and the opponent's weight is 0
one_team <- tibble(home_team = teams, home_season = paste(teams, AS_OF_SEASON),
                   away_team = teams, away_season = home_season,
                   plus = 1, minus = 0, at_home = 0)
rating_draws <- posterior_epred(fits$both, newdata = one_team)
colnames(rating_draws) <- teams
rating_draws <- rating_draws - rowMeans(rating_draws)   # 0 is now the average team

rank_draws <- t(apply(-rating_draws, 1, rank))
```

And here are our first power rankings after Week 16, without quarterbacks:

![NFL Power Rankings after Week 16, 2026](/assets/plots/r-nfl-power-rankings/rankings_plot-1.png)

The dots are posterior means with 94% HDIs, and the crosses are each team's average margin this season. Most ratings are closer to zero than the average margins, which is the **shrinkage** we'd expect from partial pooling. The model also accounts for home games, for the opponents a team has faced, and for earlier seasons.

Let's look at the top 10 in more detail. `long_run` is the long-run part of the rating, and `rank_range` is the 94% range of ranks:

| `rank` | `team` | `record` | `avg_margin` | `rating` | `hdi_94` | `long_run` | `rank_range` | `chance_best` |
|---:|:---|:---|---:|---:|:---|---:|:---|---:|
| 1 | Bills | 13-2 | 7.9 | 6.7 | 2.0 to 11.3 | 3.5 | 1 to 12 | 25.4% |
| 2 | 49ers | 13-2 | 9.1 | 6.2 | 1.4 to 10.9 | 1.9 | 1 to 13 | 18.8% |
| 3 | Chiefs | 10-5 | 7.3 | 6.1 | 1.2 to 10.9 | 4.4 | 1 to 14 | 18.4% |
| 4 | Jaguars | 11-4 | 9.9 | 5.4 | 0.6 to 10.1 | -1.3 | 1 to 15 | 12.3% |
| 5 | Seahawks | 10-5 | 7.6 | 5.3 | 0.5 to 10.1 | 2.5 | 1 to 16 | 10.4% |
| 6 | Bears | 12-3 | 5.9 | 3.9 | -0.8 to 8.7 | -0.8 | 1 to 19 | 4.0% |
| 7 | Lions | 12-3 | 5.9 | 3.5 | -1.1 to 8.5 | 0.5 | 2 to 20 | 3.0% |
| 8 | Rams | 8-7 | 3.5 | 3.1 | -1.7 to 7.8 | 2.4 | 2 to 21 | 1.9% |
| 9 | Vikings | 10-5 | 2.9 | 2.8 | -1.9 to 7.5 | 1.6 | 2 to 21 | 1.8% |
| 10 | Bengals | 10-5 | 5.3 | 2.7 | -2.2 to 7.3 | -0.7 | 2 to 22 | 1.6% |

The **Buffalo Bills** come out first, but they only have about a 25% chance of actually being the best team in the league. The top three teams are within about 0.6 points of each other, and there's about an 85% chance that the best team is one of our top five.

Interestingly, the **Jacksonville Jaguars** have the highest average margin of any team this season, but only rank fourth. We can see why in the `long_run` column: based on the last eleven seasons, they're rated below average, so our model is a bit more cautious about their good season. The Chiefs, on the other hand, have the highest long-run rating in the league, which helps them to third place.

We also notice how wide these ranges are. After 15 games, each rating is still uncertain by about 5 points in either direction, and the 94% range for the Bills' rank goes from 1st all the way to 12th. For a team in the middle of the pack, such as the Steelers, it goes from 4th to 26th. So, while we can tell the good teams from the bad ones, we shouldn't read too much into the exact order.

## How Much Should One Loss Change Our Minds?

Let's get back to the 49ers. How much a game should change a team's rating depends on the difference between the actual margin and the margin we expected before the game, which we'll call the **surprise**. After each game, a team's rating moves by a share of this surprise.

To calculate this share, we can use a **Kalman filter**[^kalman], which goes through the season one week at a time and repeats two steps:

1. **Predict:** use the current ratings to predict this week's margins.
2. **Update:** once the games are played, move each rating by a share of the surprise. The share is larger when we're unsure about the ratings, and smaller when single games are very noisy.

This isn't a new model. For fixed values of the home advantage and our three standard deviations, the filter gives us the exact ratings that our combined model implies at each point in time, without having to refit it every week. Its final ratings are within about 0.05 points of the ones from brms for every team. The code is a bit longer, so I'll refer you to the [notebook](https://github.com/csherther/nfl-analysis/blob/master/04_nfl_power_rankings_brms.Rmd) if you're interested in the details.

Here's how far a rating moves for each point of surprise, by week:

![Change in Rating for Each Point of Surprise](/assets/plots/r-nfl-power-rankings/gain-1.png)

In Week 1, a rating moves by about 0.10 points for each point of surprise, but by Week 16 that's down to about 0.04. In other words, a team has to do about 10 points better or worse than expected in Week 1 for its rating to move by 1 point, and about 23 points in Week 16. This is because we learn more about each team with every game, so there's less left to learn from the next one.

For the 49ers' loss in Kansas City, this gives us:

| `team` | `margin` | `expected` | `surprise` | `rating_before` | `rating_after` | `rank_before` | `rank_after` |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 49ers | -11 | -0.71 | -10.29 | 6.77 | 6.26 | 1 | 2 |
| Chiefs | 11 | 0.71 | 10.29 | 5.77 | 6.14 | 3 | 3 |

The model expected a close game, with the Chiefs winning at home by less than 1 point. The 49ers lost by 11, so the surprise was about 10 points, which lowered their rating by about 0.4 points. The rest of the change in the table comes from that week's other games, since every rating is relative to the league average and to the opponents a team has played.

So, the 49ers drop from 1st to 2nd place in our first model, but they're still more than 6 points better than an average team. Even if they had lost by 31 points instead of 11, their rating would only have dropped by about 0.9 points more.

### Ratings Through the Season

We can also use the filter to look at how our ratings changed over the season, using only the games played up to each week. Week 0 is the rating before the first game, which is only based on earlier seasons:

![Ratings by Week, 2026](/assets/plots/r-nfl-power-rankings/season_path-1.png)

The **Philadelphia Eagles** fell the furthest, from about 2 points better than average before the season to almost 5 points worse. The Jaguars improved the most, from about 2 points worse than average to more than 5 points better. Most of these changes built up over several weeks: a rating typically moved by about half a point in a single week, and never by more than 4 points.

## Can It Predict Games?

So far, we've only described games that were already played. For a fair test, we'll estimate the model's parameters from the 2016 to 2020 seasons only, and then predict all 1,599 games since 2021, using only the results of earlier weeks for each prediction. We'll compare our ratings to:

- **Betting spread**: our benchmark. The betting market can also react to injuries, weather and other news, so we don't expect to beat it.
- **Average margin so far**: the difference between the two teams' average margins this season, plus home advantage. This is what we'd get without partial pooling, and without accounting for opponents or earlier seasons.
- **Home advantage only**: the same prediction for every game, except at neutral sites.

| `prediction` | `rmse` | `mean_abs_error` | `winner_correct` |
|:---|---:|---:|---:|
| Betting spread | 12.521 | 9.674 | 0.669 |
| Our ratings | 13.124 | 10.242 | 0.629 |
| Home advantage only | 14.091 | 10.966 | 0.537 |
| Average margin so far | 14.694 | 11.505 | 0.604 |

`rmse` and `mean_abs_error` are both typical errors in points, so lower is better. `winner_correct` is the share of games in which the predicted winner won.

As expected, the spread does best, with a typical error of 12.5 points compared with 13.1 for our ratings. It also picks the winner in 67% of games, compared with 63% for our model. Still, our model closes about 60% of the gap between knowing only the home advantage and the spread, using nothing but final scores.

Surprisingly, the average margin has a larger typical error than ignoring the teams altogether. The margins do contain useful information, since they pick the winner in about 60% of games, but taken at face value they're much too extreme, particularly in the first few weeks of a season. By pulling the ratings towards the average, and by using earlier seasons as a starting point, our model avoids this problem.

We can also check whether our ratings know anything that the spread doesn't, by predicting the actual margin from both at the same time:

``` r
spread_fit <- brm(margin ~ 1 + spread + model, data = predictions,
                prior = c(prior(normal(0, 1), class = b), prior(normal(13, 3), class = sigma)),
                chains = 4, iter = 2000, seed = SEED, refresh = 0, silent = 2)
```

| `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|---:|---:|---:|---:|
| b_spread | 1.04 | 0.09 | 0.89 | 1.21 |
| b_model | 0.03 | 0.10 | -0.15 | 0.22 |

The coefficient for our model is close to zero, and its interval includes zero. So, once we know the spread, we don't see any sign that our ratings add to it.

### Model Critique
{: .no_toc}

Lastly, let's check whether we can trust the win probabilities from our model. If it gives the home team a 70% chance, the home team should win about 70% of those games:

![Predicted vs Actual Home Wins](/assets/plots/r-nfl-power-rankings/calibration-1.png)

The points follow the dashed line fairly well, so our win probabilities are about right on average. The intervals for the margins hold up, too: 93.1% of the games fall inside of the model's 94% intervals, and 79.5% inside of its 80% intervals.

## Adding the Quarterback

So far, our model doesn't know who is playing. If a team has to replace its quarterback, the rating still includes all the games that the previous one started. Since the quarterback is usually seen as the most important player on the field, let's give each of them a rating as well.

The schedule from nflverse has the starting quarterbacks for every game. Some of the listed starters since 2022 never threw a pass in that game, so we replace them with the quarterback who did. For Week 17, we use the starters expected as of December 31st. In brms, we can add them with another multi-membership term:

``` r
# The combined model from above, plus a rating for each quarterback
qb_formula <- margin ~ 0 + at_home +
  (1 | mm(home_team, away_team, weights = cbind(plus, minus), scale = FALSE)) +
  (1 | mm(home_season, away_season, weights = cbind(plus, minus), scale = FALSE)) +
  (1 | mm(home_qb, away_qb, weights = cbind(plus, minus), scale = FALSE))

# The same, plus an effect for new quarterbacks
qb_new_formula <- update(qb_formula, . ~ . + new_qb)
```

Many quarterbacks only started a handful of games, so partial pooling keeps their ratings close to the average. However, a quarterback who has just started playing is likely worse than the average starter. That's what `new_qb` is for: it's 1 if only the home team's quarterback has started fewer than 10 games before, -1 if that's only the case for the away team, and 0 otherwise.

Fitted to all seasons, the model gives us these parameters, in points:

| `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|---:|---:|---:|---:|
| home advantage | 1.73 | 0.22 | 1.31 | 2.15 |
| new quarterback | -2.90 | 0.59 | -4.02 | -1.77 |
| sd between quarterbacks | 3.41 | 0.44 | 2.62 | 4.27 |
| sd between team seasons | 3.18 | 0.27 | 2.67 | 3.70 |
| sd between teams | 2.37 | 0.48 | 1.56 | 3.33 |
| sd of a single game | 12.06 | 0.17 | 11.75 | 12.39 |

Quarterbacks differ about as much as team seasons do, and more than the long-run ratings of the teams. We also see that a new quarterback costs a team about 3 points. The model samples well again, with no divergences and a maximum $\hat{R}$ of 1.002.

### Does It Predict Better?

Let's repeat our test on the games since 2021, where we again only use the 2016 to 2020 seasons to estimate the parameters:

| `prediction` | `rmse` | `mean_abs_error` | `winner_correct` |
|:---|---:|---:|---:|
| Betting spread | 12.521 | 9.674 | 0.669 |
| Our ratings | 13.124 | 10.242 | 0.629 |
| With quarterbacks | 12.944 | 10.102 | 0.647 |
| With quarterbacks and new_qb | 12.883 | 10.040 | 0.646 |

Knowing the quarterback improves our predictions. The typical error drops from 13.1 to 12.9 points, which closes about 40% of the gap between our ratings and the spread. The spread still does better, though.

The version with `new_qb` is slightly better than the one without it, by about 0.06 points. Since it also makes sense that quarterbacks with little experience are worse on average, we'll use this version for our rankings.

One caveat is that we use the quarterbacks who played in each game. They're usually known by kickoff, but not always a few days earlier.

## The Final Rankings

The model uses all games from 2016 up to Week 16 of this season, and gives us two kinds of ratings: one for each team apart from its quarterback, which is the sum of the long-run and season parts, and one for each quarterback. For our rankings, we add the two together, using the quarterback who is expected to start the team's next game, in Week 17.

Let's take the Steelers as an example. Their team rating is based on all of their games, including the 10 that Aaron Rodgers started this season. Since Drew Allar is expected to start in Week 17, we add his rating to it instead of Rodgers'. With Rodgers, the Steelers would be rated about 5 points higher:

![NFL Power Rankings with Quarterbacks, Week 17, 2026](/assets/plots/r-nfl-power-rankings/qb_rankings_plot-1.png)

The dots are the new ratings with their 94% HDIs, and the crosses are the ratings from our first model. Here is the new top 10:

| `rank` | `rank_before` | `team` | `quarterback` | `rating` | `rating_before` | `hdi_94` | `chance_best` |
|---:|---:|:---|:---|---:|---:|:---|---:|
| 1 | 2 | 49ers | Brock Purdy | 8.8 | 6.2 | 4.3 to 13.3 | 38.2% |
| 2 | 1 | Bills | Josh Allen | 7.9 | 6.7 | 3.5 to 12.1 | 23.2% |
| 3 | 3 | Chiefs | Patrick Mahomes | 7.5 | 6.1 | 3.1 to 11.9 | 16.8% |
| 4 | 5 | Seahawks | Sam Darnold | 6.3 | 5.3 | 1.7 to 10.9 | 8.5% |
| 5 | 4 | Jaguars | Trevor Lawrence | 5.5 | 5.4 | 0.9 to 10.1 | 4.6% |
| 6 | 6 | Bears | Caleb Williams | 4.9 | 3.9 | 0.0 to 9.6 | 3.3% |
| 7 | 7 | Lions | Jared Goff | 4.2 | 3.5 | 0.2 to 8.8 | 1.4% |
| 8 | 10 | Bengals | Joe Burrow | 4.0 | 2.7 | -0.5 to 8.2 | 1.2% |
| 9 | 8 | Rams | Matthew Stafford | 3.5 | 3.1 | -0.8 to 7.9 | 0.6% |
| 10 | 12 | Broncos | Bo Nix | 3.1 | 1.8 | -1.6 to 7.5 | 0.6% |

The **San Francisco 49ers** move past the Bills into first place, and there's about a 38% chance that they're the best team in the league, compared with 23% for the Bills. The top seven are still the same teams as before.

Further down, there are larger changes. The Steelers fall the furthest, from 16th to 25th place, with Drew Allar as their starter instead of Aaron Rodgers. The model expects a difference of about 5 points between the two, although the 94% HDI is very wide, from -1.7 to 12.7 points, since Allar hasn't started a game yet.

Let's also look at the two parts of each rating. For the teams, 0 is the average of all 32 teams, and for the quarterbacks, it's the average of the 32 expected starters. Here are the top 10 teams again, where the parts don't always add up exactly because of rounding:

| `rank` | `team` | `team_rating` | `quarterback` | `qb_rating` | `rating` |
|---:|:---|---:|:---|---:|---:|
| 1 | 49ers | 2.9 | Brock Purdy | 5.9 | 8.8 |
| 2 | Bills | 1.6 | Josh Allen | 6.3 | 7.9 |
| 3 | Chiefs | 1.4 | Patrick Mahomes | 6.1 | 7.5 |
| 4 | Seahawks | 4.7 | Sam Darnold | 1.6 | 6.3 |
| 5 | Jaguars | 4.5 | Trevor Lawrence | 1.0 | 5.5 |
| 6 | Bears | 3.4 | Caleb Williams | 1.5 | 4.9 |
| 7 | Lions | 0.9 | Jared Goff | 3.4 | 4.2 |
| 8 | Bengals | 1.3 | Joe Burrow | 2.8 | 4.0 |
| 9 | Rams | 3.0 | Matthew Stafford | 0.5 | 3.5 |
| 10 | Broncos | 0.6 | Bo Nix | 2.6 | 3.1 |

The 49ers, Bills and Chiefs are in the top three mainly because of their quarterbacks, who have the three highest ratings of all expected starters. Apart from the quarterback, the Seahawks and the Jaguars are the best teams.

We shouldn't read too much into this split, though. If a quarterback has started nearly all of his team's games for several years, such as Josh Allen for the Bills, the model can't fully tell how much of the results are due to him, and how much to the rest of the team. The sum of the two is more reliable than its parts.

### How Do We Compare?

Let's put our top 10 next to one of the opinion-based rankings, NFL.com, and one that's calculated from data, ESPN's FPI. Both are as of December 29th, 2026, after all games of Week 16:

| `team` | `our rank` | `NFL.com` | `ESPN FPI` |
|:---|---:|---:|---:|
| 49ers | 1 | 3 | 1 |
| Bills | 2 | 1 | 2 |
| Chiefs | 3 | 6 | 4 |
| Seahawks | 4 | 5 | 5 |
| Jaguars | 5 | 7 | 3 |
| Bears | 6 | 2 | 7 |
| Lions | 7 | 4 | 8 |
| Bengals | 8 | 11 | 9 |
| Rams | 9 | 15 | 6 |
| Broncos | 10 | 8 | 11 |

Our top five are the same teams as in FPI, in a slightly different order, even though FPI uses a lot more information than we do.

The differences to NFL.com are larger. The Bears and the Lions, who are both 12-3, rank higher there than in our model, while the 8-7 Rams rank much lower. This suggests that wins and losses play a bigger role in that ranking, whereas our model only looks at margins. We can see the same thing further down the list: the Giants have a winning record at 8-6-1 and rank 12th on NFL.com, but they've been outscored by their opponents this season, and our model has them in 21st place.

## What About Week 17?

With our final ratings, we can also predict the games of Week 17. Here are the six games with the clearest favorites:

| `home` | `away` | `expected_margin` | `home_win` |
|:---|:---|---:|---:|
| 49ers | Eagles | 18.2 | 92% |
| Dolphins | Bills | -14.9 | 12% |
| Chargers | Chiefs | -8.6 | 25% |
| Bengals | Ravens | 8.0 | 74% |
| Jaguars | Commanders | 7.5 | 72% |
| Cowboys | Giants | 5.0 | 65% |

The 49ers have the best chance of any team, at 92% at home against the Eagles. For eight of the 16 games, however, our model gives neither team more than a 60% chance.

Please keep in mind that these predictions only know the final scores of past games and the expected quarterbacks. In the last weeks of a season this is a particular problem, because teams that already have their playoff spot may rest their starters.

## Further areas of exploration

There are a number of ways we could improve our rankings:

- Our model assumes that a team's strength **stays the same during a season**, so a game in Week 1 counts as much as one last week. It might be better to let it drift from week to week, as Glickman and Stern do.
- **All earlier seasons count the same** for the long-run rating, so last season has no more weight than one ten years ago.
- **All points count the same**, including a late touchdown in a game that was already decided. With play-by-play data, we could leave out those plays, or model offense and defense separately.
- The model **doesn't know about injuries** to players other than the quarterback.
- **Each quarterback has one rating for all seasons**, so the model doesn't account for young quarterbacks who improve or older ones who decline. It also can't fully separate a quarterback from his team if he has started nearly all of its games.

If you're interested in other examples of Bayesian modeling with NFL data, I've also written about [fourth down attempts](/pymc3/python/2019/12/08/nfl-4thdown-attempts.html) and [field goals](/pymc3/python/2020/01/10/nfl-field-goals-bayes.html).

As always, please [let me know](/about) if you have any comments or questions about this post.

## Notes

[^nflverse]: [nflverse](https://nflverse.nflverse.com/), a collection of R packages and data for NFL analytics

[^waic-loo]: [Practical Bayesian model evaluation using leave-one-out cross-validation and WAIC](https://link.springer.com/article/10.1007%2Fs11222-016-9696-4)

[^glickman-stern]: [A State-Space Model for National Football League Scores](https://doi.org/10.1080/01621459.1998.10474084), Mark E. Glickman and Hal S. Stern, Journal of the American Statistical Association, 1998 ([PDF](https://www.glicko.net/research/nfl.pdf))

[^kalman]: [Kalman filter on Wikipedia](https://en.wikipedia.org/wiki/Kalman_filter)
