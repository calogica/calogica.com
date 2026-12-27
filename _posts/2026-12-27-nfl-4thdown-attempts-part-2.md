---
title:  "Are NFL Teams Really Getting More Aggressive on Fourth Down?"
date:   2026-12-27 8:00AM
excerpt: "In part 2 of our look at NFL Fourth Down Attempts, we'll combine our models, check how well they fit, and find out whether teams are making different decisions."
categories: [r, brms]
permalink: /r/brms/2026/12/27/nfl-4thdown-attempts-part-2.html
toc: true
toc_label: "What we'll cover"
toc_icon: "football-ball"
toc_sticky: true
---

{: .notice--info}
This is **part 2 of 2** on modeling NFL **Fourth Down Attempts** using Bayesian Modeling and brms. If you haven't read it yet, I'd recommend starting with [part 1](/pymc3/python/2019/12/08/nfl-4thdown-attempts.html), which covers the basics of fourth downs, our dataset and the Bayesian workflow.

In part 1, we built separate models for seasons, teams and weeks, and saw that teams have been going for it on fourth down a lot more often since 2020. In this post, we'll combine those models and check how well the result fits our data. Then we'll look at whether coaches are really making different decisions, or if teams just find themselves in easier situations.

## Where We Left Off

We're using play-by-play data for the 2016 through 2026 regular seasons from the `nflfastR` package[^nflfastr], with games through December 26th, 2026. As a reminder, here are our definitions:

- A **fourth down** is a fourth down play where the team ran, passed, punted or tried a field goal.
- An **attempt** is a run or a pass. Punts and field goals both count as deciding not to go for it.

Our dataset has one row for each team and week, where `n` is the number of fourth downs and `y` is the number of attempts:

``` r
library(tidyverse)
library(brms)
library(tidybayes)
library(nflfastR)

# brms needs this for the LOO step, so check before the long fits
stopifnot("Please install extraDistr" = requireNamespace("extraDistr", quietly = TRUE))

options(mc.cores = 4)
theme_set(theme_minimal(base_size = 12))
SEED <- 42
SEASONS <- 2016:2026
```

``` r
fourth_downs <- load_pbp(SEASONS) |>
  as_tibble() |>
  filter(season_type == "REG", down == 4,
         play_type %in% c("pass", "run", "punt", "field_goal"))

plays <- fourth_downs |>
  transmute(season, week, team = posteam, game_id, game_date = as.Date(game_date),
            attempt = play_type %in% c("pass", "run"),
            converted = attempt & fourth_down_converted %in% 1)

df <- plays |>
  summarise(n = n(), y = sum(attempt), .by = c(season, week, team)) |>
  arrange(season, week, team)
```

All of our models use a *Beta-Binomial* likelihood, with the same priors and settings as in part 1:

``` r
base_priors <- c(prior(normal(-1.5, 1), class = Intercept),
                 prior(exponential(0.01), class = phi))
group_priors <- c(base_priors, prior(normal(0, 0.5), class = sd))

fit_attempts <- function(formula, priors, data = df) {
  brm(formula, data = data, family = beta_binomial(), prior = priors,
      chains = 4, iter = 3500, warmup = 1500, seed = SEED,
      control = list(adapt_delta = 0.95), refresh = 0, silent = 2)
}
```

{: .notice--info}
The code for both posts is in the [R Markdown file](https://github.com/csherther/nfl-analysis/blob/master/01_nfl_fourth_down_attempts_brms.Rmd) in the Github repo accompanying this series, [https://github.com/csherther/nfl-analysis](https://github.com/csherther/nfl-analysis)

## Combined Model

In part 1, we looked at one group at a time. However, every fourth down in our dataset belongs to a season, a team *and* a week, so let's put all three in the same model:

``` r
fits <- list(
  combined = fit_attempts(y | trials(n) ~ 1 + (1 | season) + (1 | team) + (1 | week), group_priors)
)
```

This allows us to estimate, for example, how aggressive a team is while accounting for the fact that all teams have become more aggressive over the years.

The model samples well, with no divergences and a maximum $\hat{R}$ of 1.004. Here is how much seasons, teams and weeks differ from each other (`sd`, on the log-odds scale):

| `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|---:|---:|---:|---:|
| b_Intercept | -1.542 | 0.091 | -1.714 | -1.366 |
| sd_season__Intercept | 0.274 | 0.069 | 0.174 | 0.433 |
| sd_team__Intercept | 0.162 | 0.027 | 0.117 | 0.217 |
| sd_week__Intercept | 0.051 | 0.024 | 0.007 | 0.100 |
| phi | 38.645 | 5.076 | 30.537 | 49.519 |

These are very close to what we saw when we modeled each group by itself.

### Model Critique
{: .no_toc}

Let's plot `theta` by season, by week and by team. Since all three are in the same model now, we'll look at one of them at a time and hold the other two at their average. For example, the estimates by season are for an average team in an average week. We'll start with **seasons** and **weeks**:

``` r
raw_rate <- function(group) {
  df |>
    summarise(observed = sum(y) / sum(n), .by = all_of(group)) |>
    arrange(.data[[group]])
}

combined_effect <- function(group) {
  raw_rate(group) |>
    mutate(n = 1) |>
    add_epred_draws(fits$combined, re_formula = as.formula(paste0("~ (1 | ", group, ")"))) |>
    group_by(level = as.character(.data[[group]]), observed) |>
    mean_hdci(theta = .epred, .width = 0.94) |>
    mutate(group = group)
}

combined_est <- map(c("season", "team", "week"), combined_effect) |> list_rbind()
combined_range <- range(combined_est$.lower, combined_est$.upper, combined_est$observed)

combined_est |>
  filter(group != "team") |>
  mutate(level = as.integer(level)) |>
  ggplot(aes(level, theta)) +
  geom_pointrange(aes(ymin = .lower, ymax = .upper), color = "steelblue", size = 0.3) +
  geom_point(aes(y = observed), shape = 4) +
  facet_wrap(~group, scales = "free_x", labeller = as_labeller(c(season = "By season", week = "By week"))) +
  scale_x_continuous(breaks = scales::breaks_width(2)) +
  scale_y_continuous(labels = scales::percent, limits = combined_range) +
  labs(title = "Fourth down attempt % by season and week, combined model",
       subtitle = "Posterior means with 94% HDIs, other groups at their average. Crosses: observed", x = NULL, y = NULL)
```

![Combined Model Estimates by Season and Week](/assets/plots/r-nfl-fourth-down/combined_time_plot-1.png)

As in part 1, dots are posterior means with 94% HDIs, and crosses are the observed rates. The jump in 2020 is easy to spot, while the weeks only show a slight upward trend.

The estimates for seasons are very close to the observed rates, but we see more **shrinkage** for weeks. **Week 18** stands out, with an observed rate of about 22% and an estimate of about 18%. Since that week only exists since 2021, when teams were already more aggressive, our model attributes a good part of the difference to the seasons rather than the week, and shrinks what's left.

Using the same scale, here are our **teams**:

``` r
combined_est |>
  filter(group == "team") |>
  ggplot(aes(theta, fct_reorder(level, theta))) +
  geom_pointrange(aes(xmin = .lower, xmax = .upper), color = "steelblue", size = 0.3) +
  geom_point(aes(x = observed), shape = 4) +
  scale_x_continuous(labels = scales::percent, limits = combined_range) +
  labs(title = "Fourth down attempt % by team, combined model",
       subtitle = "Posterior means with 94% HDIs, average season and week. Crosses: observed", x = NULL, y = NULL)
```

![Combined Model Estimates by Team](/assets/plots/r-nfl-fourth-down/combined_team_plot-1.png)

Here, the most and least aggressive teams are pulled towards the average, by about 1 percentage point for the Eagles and the Seahawks.

We see that **season** matters the most, with a range of about 10 percentage points between 2017 and 2025, followed by **team**, with about 8 points between the Seahawks and the Eagles. The difference between **weeks** is less than 2 points.

These estimates look reasonable, but do they add up to a model that could have generated our data? To find out, we can run a **posterior predictive check**: we use the model to simulate the number of attempts for every team and week 2,000 times, and compare those simulations to what actually happened.

``` r
# Mean and 94% interval
summarise_draws94 <- \(x) tibble(rate = mean(x), lower = quantile(x, 0.03), upper = quantile(x, 0.97))

simulate_attempts <- function(fit) {
  set.seed(SEED)
  posterior_predict(fit, ndraws = 2000)  # simulations x team-weeks
}
sims <- map(fits, simulate_attempts)

weekly_stats <- \(y) c(`no attempts` = mean(y == 0), `3 or more attempts` = mean(y >= 3),
                      `sd of weekly rate` = sd(y / df$n))
apply(sims$combined, 1, weekly_stats) |>
  apply(1, summarise_draws94) |>
  list_rbind(names_to = "statistic") |>
  mutate(observed = weekly_stats(df$y), .after = statistic) |>
  rename(simulated = rate) |>
  mutate(across(where(is.double), \(x) round(x, 3)))
```

| `statistic` | `observed` | `simulated` | `lower` | `upper` |
|:---|---:|---:|---:|---:|
| no attempts | 0.310 | 0.303 | 0.288 | 0.318 |
| 3 or more attempts | 0.154 | 0.149 | 0.139 | 0.160 |
| sd of weekly rate | 0.163 | 0.166 | 0.162 | 0.170 |

That's a pretty good match. For example, teams didn't go for it at all in 31% of our team-weeks, vs 30% in our simulations.

A single week only has about 7 fourth downs per team, so it's hard to tell from weekly numbers whether the model is wrong about a particular team. Let's also compare attempt rates over a whole season: for each team, we take all of its fourth downs in a season, calculate how often it went for it, and check whether that falls within the range our model simulates. Our combined model only has a single effect for each team across all 11 seasons, i.e. it assumes that a team that's more aggressive than the rest of the league stays that way. If teams changed their approach over the years, this is where we'd expect the model to struggle.

``` r
cells <- df |>
  mutate(cell = paste(season, team)) |>
  summarise(n = sum(n), y = sum(y), .by = c(cell, season, team)) |>
  arrange(cell)

# Simulated attempt rate for each team-season: cells x simulations
cell_rates <- map(sims, \(s) rowsum(t(s), paste(df$season, df$team))[cells$cell, ] / cells$n)

cell_check <- map(cell_rates, \(r) {
  cells |> mutate(observed = y / n, predicted = rowMeans(r),
                  lower = apply(r, 1, quantile, 0.03), upper = apply(r, 1, quantile, 0.97),
                  outside = observed < lower | observed > upper)
}) |>
  list_rbind(names_to = "model")

count_outside <- function(name) {
  cell_check |>
    filter(model == name) |>
    summarise(team_seasons = n(), n_outside = sum(outside), share_outside = mean(outside))
}
count_outside("combined")

cell_check |>
  filter(model == "combined", outside) |>
  arrange(desc(abs(observed - predicted))) |>
  select(season, team, observed, predicted, lower, upper) |>
  mutate(across(where(is.double) & !season, \(x) round(x, 3)))
```

| `team_seasons` | `n_outside` | `share_outside` |
|---:|---:|---:|
| 352 | 15 | 0.043 |

Interestingly, only 15 out of 352 team-seasons fall outside of the model's 94% range. We'd expect about 21 by chance alone, so the combined model holds up pretty well here, too.

Let's take a look at the three most aggressive teams, and the least aggressive one:

``` r
cell_check |>
  filter(model == "combined", team %in% c("DET", "PHI", "CAR", "SEA")) |>
  mutate(team = factor(team, c("DET", "PHI", "CAR", "SEA"))) |>
  ggplot(aes(season)) +
  geom_ribbon(aes(ymin = lower, ymax = upper), fill = "steelblue", alpha = 0.25) +
  geom_line(aes(y = predicted), color = "steelblue") +
  geom_point(aes(y = observed, color = outside)) +
  facet_wrap(~team) +
  scale_x_continuous(breaks = seq(2016, 2026, 2)) +
  scale_y_continuous(labels = scales::percent) +
  scale_color_manual(values = c("grey20", "firebrick"), guide = "none") +
  labs(title = "Observed attempt % against the combined model's simulations",
       subtitle = "Line and band: simulated mean and 94% range. Dots: observed, red if outside the range",
       x = NULL, y = NULL)
```

![Combined Model Posterior Predictive Check](/assets/plots/r-nfl-fourth-down/combined_ppc_plot-1.png)

The Detroit Lions (`DET`) stand out. They were *below* the model's estimates from 2016 through 2020, and then well above them from 2021 through 2024, when they went for it on 31% to 34% of their fourth downs.

Of course, if we look at enough teams, we're bound to find one that looks unusual. So, to be fair to our model, we'll take the largest average miss over any four seasons, for *any* team, and compare it to the largest one we find in each of our simulations:

``` r
by_team <- order(cells$team, cells$season)
start <- which(cells$season[by_team] <= max(cells$season) - 3)  # first season of each stretch

# Average miss over each four-season stretch: stretches x simulations
stretch_miss <- function(miss) {
  m <- as.matrix(miss)[by_team, , drop = FALSE]
  (m[start, , drop = FALSE] + m[start + 1, ] + m[start + 2, ] + m[start + 3, ]) / 4
}

# Largest four-season miss for any team, observed and in each simulation
largest_streak <- function(r) {
  predicted <- rowMeans(r)
  observed <- stretch_miss(cells$y / cells$n - predicted)[, 1]
  largest <- which.max(abs(observed))
  first <- cells[by_team[start[largest]], ]
  simulated <- apply(abs(stretch_miss(r - predicted)), 2, max)
  tibble(team = first$team, seasons = paste0(first$season, "-", first$season + 3),
         average_miss = observed[largest], simulated_mean = mean(simulated),
         simulated_upper = quantile(simulated, 0.97),
         share_as_large = mean(simulated >= abs(observed[largest]))) |>
    mutate(across(where(is.double), \(x) round(x, 3)))
}

largest_streak(cell_rates$combined)
```

| `team` | `seasons` | `average_miss` | `simulated_mean` | `simulated_upper` | `share_as_large` |
|:---|:---|---:|---:|---:|---:|
| DET | 2021-2024 | 0.092 | 0.067 | 0.089 | 0.019 |

The Lions averaged about 9 percentage points above the model's estimates from 2021 to 2024. Only about 2% of our simulations have a streak that large for any team, so this is likely a real change in Detroit rather than just noise.

## Team by Season Model

### Model Building/Expansion
{: .no_toc}

One way to let teams change their approach is to add another level to our model, with an effect for each combination of team and season:

``` r
fits$team_season <- fit_attempts(y | trials(n) ~ 1 + (1 | season) + (1 | team) + (1 | week) + (1 | season:team),
                                 group_priors)
```

Again, there are no divergences, and the maximum $\hat{R}$ is 1.004.

### Inference
{: .no_toc}

Let's first look at how much our groups differ from each other in this model:

``` r
posterior_summary(fits$team_season, variable = c("^sd_", "phi"), regex = TRUE, probs = c(0.03, 0.97)) |>
  as_tibble(rownames = "parameter") |>
  mutate(across(where(is.double), \(x) round(x, 3)))
```

| `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|---:|---:|---:|---:|
| sd_season__Intercept | 0.272 | 0.070 | 0.172 | 0.432 |
| sd_season:team__Intercept | 0.086 | 0.037 | 0.009 | 0.147 |
| sd_team__Intercept | 0.160 | 0.028 | 0.114 | 0.219 |
| sd_week__Intercept | 0.051 | 0.024 | 0.007 | 0.100 |
| phi | 40.644 | 5.940 | 31.655 | 53.826 |

The `sd` for `season:team` is about half of the one for teams. In other words, the differences *between* teams are larger than the changes *within* a team from season to season, at least as far as this model can tell. The estimates for seasons, teams and weeks are practically the same as in our combined model.

### Model Critique
{: .no_toc}

So, does this help us with the Lions? Let's plot the estimates from both models for the same four teams:

``` r
cell_check |>
  filter(team %in% c("DET", "PHI", "CAR", "SEA")) |>
  mutate(team = factor(team, c("DET", "PHI", "CAR", "SEA")),
         model = recode(model, combined = "Combined", team_season = "Team by season")) |>
  ggplot(aes(season)) +
  geom_line(aes(y = predicted, color = model), linewidth = 0.8) +
  geom_point(aes(y = observed), color = "grey20") +
  facet_wrap(~team) +
  scale_x_continuous(breaks = seq(2016, 2026, 2)) +
  scale_y_continuous(labels = scales::percent) +
  scale_color_manual(values = c("steelblue", "darkorange")) +
  labs(title = "Fourth down attempt %, combined vs team by season model",
       subtitle = "Lines: model estimates. Dots: observed", x = NULL, y = NULL, color = NULL) +
  theme(legend.position = "top")
```

![Combined vs Team by Season Model](/assets/plots/r-nfl-fourth-down/team_season_plot-1.png)

The two lines are very close to each other. For Detroit, the new model moves a little closer to the observed values from 2021 through 2024, but still falls well short of them.

We can also repeat both of our checks from above, after rerunning the simulations with the new model included:

``` r
count_outside("team_season")
largest_streak(cell_rates$team_season)
```

| `team_seasons` | `n_outside` | `share_outside` |
|---:|---:|---:|
| 352 | 8 | 0.023 |

| `team` | `seasons` | `average_miss` | `simulated_mean` | `simulated_upper` | `share_as_large` |
|:---|:---|---:|---:|---:|---:|
| DET | 2021-2024 | 0.082 | 0.069 | 0.091 | 0.094 |

Only 8 team-seasons now fall outside of the 94% range, down from 15. However, that's to be expected, since we gave the model a separate effect for each of them. The Lions' average miss only drops from about 9 to 8 percentage points.

This makes sense if we think about what we've asked the model to do. Each team-season gets its own effect, but those effects don't know about each other. The model has no concept of the Lions being aggressive in 2022 *because* they were aggressive in 2021. With only about 115 fourth downs per team and season, there isn't a lot of evidence to pull any one of them away from the average.

So, is the additional complexity worth it? We'll find out when we compare our models below.

## Coach Model

### Model Building/Expansion
{: .no_toc}

If a team changes its approach on fourth down, there may be a good reason for it: a new **head coach**. In fact, 2021 was Dan Campbell's first season as head coach of the Lions. So, instead of a separate effect for each team and season, let's try one for each coach.

`nflfastR` has the head coach of both teams for every game. However, for seven mid-season changes, it keeps listing the coach who was let go, so we'll add those interim coaches[^interim-coaches] ourselves:

``` r
# First week under each interim coach
interims <- tribble(
  ~season, ~team, ~from_week, ~interim,
  2016, "LA",  15, "John Fassel",
  2019, "CAR", 14, "Perry Fewell",
  2024, "NYJ",  6, "Jeff Ulbrich",
  2024, "NO",  10, "Darren Rizzi",
  2024, "CHI", 14, "Thomas Brown",
  2025, "TEN",  7, "Mike McCoy",
  2025, "NYG", 11, "Mike Kafka"
)

coaches <- fourth_downs |>
  distinct(season, week, team = posteam, coach = if_else(posteam == home_team, home_coach, away_coach)) |>
  left_join(interims, by = c("season", "team")) |>
  mutate(coach = if_else(!is.na(from_week) & week >= from_week, interim, coach)) |>
  select(season, week, team, coach)

df_coach <- left_join(df, coaches, by = c("season", "week", "team"))
stopifnot(nrow(df_coach) == nrow(df), !anyNA(df_coach$coach))
```

This gives us 107 head coaches, 89 of whom only show up with a single team. We'll add them to our combined model:

``` r
fits$coach <- fit_attempts(y | trials(n) ~ 1 + (1 | season) + (1 | team) + (1 | week) + (1 | coach),
                           group_priors, data = df_coach)
```

All seasons under the same coach now share information, and coaches take their effect with them when they move to a new team.

### Inference
{: .no_toc}

The model samples well again, with no divergences and a maximum $\hat{R}$ of 1.002. Here are the differences between our groups:

``` r
posterior_summary(fits$coach, variable = c("^sd_", "phi"), regex = TRUE, probs = c(0.03, 0.97)) |>
  as_tibble(rownames = "parameter") |>
  mutate(across(where(is.double), \(x) round(x, 3)))

# How likely is it that coaches differ more than teams?
as_draws_df(fits$coach) |>
  as_tibble() |>
  summarise(prob_coach_larger = mean(sd_coach__Intercept > sd_team__Intercept))
```

| `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|---:|---:|---:|---:|
| sd_coach__Intercept | 0.150 | 0.030 | 0.096 | 0.207 |
| sd_season__Intercept | 0.261 | 0.070 | 0.162 | 0.421 |
| sd_team__Intercept | 0.103 | 0.039 | 0.021 | 0.174 |
| sd_week__Intercept | 0.051 | 0.024 | 0.007 | 0.100 |
| phi | 41.464 | 5.882 | 32.201 | 53.868 |

| `prob_coach_larger` |
|---:|
| 0.782 |

Interestingly, the `sd` for teams drops from 0.16 in our combined model to 0.10, while the one for coaches is 0.15. So, some of what looked like differences between teams may really be differences between their coaches. We can't be too sure about this, though. The model only gives a probability of about 78% that coaches differ more than teams, and since most coaches only ever show up with one team, it's hard to tell the two apart.

Let's look at the 10 most and the 10 least aggressive coaches, again holding season, team and week at their average:

``` r
df_coach |>
  summarise(observed = sum(y) / sum(n), .by = coach) |>
  mutate(n = 1) |>
  add_epred_draws(fits$coach, re_formula = ~ (1 | coach)) |>
  group_by(coach, observed) |>
  mean_hdci(theta = .epred, .width = 0.94) |>
  ungroup() |>
  filter(min_rank(theta) <= 10 | min_rank(desc(theta)) <= 10) |>
  ggplot(aes(theta, fct_reorder(coach, theta))) +
  geom_vline(xintercept = plogis(fixef(fits$coach)["Intercept", "Estimate"]),
             linetype = "dashed", color = "grey50") +
  geom_pointrange(aes(xmin = .lower, xmax = .upper), color = "steelblue", size = 0.3) +
  geom_point(aes(x = observed), shape = 4) +
  scale_x_continuous(labels = scales::percent) +
  labs(title = "Fourth down attempt % by head coach, 10 highest and 10 lowest",
       subtitle = "Posterior means with 94% HDIs. Dashed line: average coach. Crosses: observed",
       x = NULL, y = NULL)
```

![Fourth Down Attempts by Head Coach](/assets/plots/r-nfl-fourth-down/coach_plot-1.png)

Dan Campbell comes out on top, at about 23%, and he's the only coach whose entire 94% interval is on one side of the average (the dashed line). For everybody else, there's still a good amount of uncertainty.

The observed rates (crosses) are often quite far from the estimates. Some of that is **shrinkage**: Chris Tabor went for it on 36% of his fourth downs, but he only had 61 of them as the Panthers' interim coach, so our model pulls him back to about 20%. But the model also takes into account *when* and *where* somebody coached. For example, Jim Caldwell's observed rate of about 9% is from 2016 and 2017, when all teams were a lot less aggressive.

### Model Critique
{: .no_toc}

After rerunning our simulations with the new model included, let's go back to our four teams:

``` r
cell_check |>
  filter(model != "team_season", team %in% c("DET", "PHI", "CAR", "SEA")) |>
  mutate(team = factor(team, c("DET", "PHI", "CAR", "SEA")),
         model = recode(model, combined = "Combined", coach = "Coach")) |>
  ggplot(aes(season)) +
  geom_line(aes(y = predicted, color = model), linewidth = 0.8) +
  geom_point(aes(y = observed), color = "grey20") +
  facet_wrap(~team) +
  scale_x_continuous(breaks = seq(2016, 2026, 2)) +
  scale_y_continuous(labels = scales::percent) +
  scale_color_manual(values = c(Combined = "steelblue", Coach = "darkorange")) +
  labs(title = "Fourth down attempt %, combined vs coach model",
       subtitle = "Lines: model estimates. Dots: observed", x = NULL, y = NULL, color = NULL) +
  theme(legend.position = "top")
```

![Combined vs Coach Model](/assets/plots/r-nfl-fourth-down/coach_team_plot-1.png)

This time, we do see a difference for Detroit. The coach model is lower than the combined model before 2021, jumps when Campbell takes over, and gets a lot closer to the observed values on both sides of that change. For the Seahawks, on the other hand, nothing much changes.

Here are our two checks for the new model:

``` r
count_outside("coach")
largest_streak(cell_rates$coach)
```

| `team_seasons` | `n_outside` | `share_outside` |
|---:|---:|---:|
| 352 | 6 | 0.017 |

| `team` | `seasons` | `average_miss` | `simulated_mean` | `simulated_upper` | `share_as_large` |
|:---|:---|---:|---:|---:|---:|
| DET | 2021-2024 | 0.059 | 0.069 | 0.091 | 0.846 |

The Lions' average miss from 2021 to 2024 is now 6 percentage points, down from about 9 in the combined model. About 85% of our simulations have a streak at least that large for some team, so it's no longer unusual.

However, there are a couple of caveats:
- We came up with this model partly *because* of the Lions, so we can't treat its better fit for Detroit as independent evidence that it's the right one.
- It assumes that a coach's approach never changes. For 2025 and 2026, it expects the Lions to go for it on about 30% and 27% of their fourth downs, when they actually did so on 27% and 23%.

## Model Comparison

As in part 1, we'll use leave-one-out cross-validation, or LOO[^waic-loo], to compare our models. Higher values of `elpd` are better. To see whether we need both coach and team, we'll also fit a version of the coach model without teams:

``` r
fits$coach_only <- fit_attempts(y | trials(n) ~ 1 + (1 | season) + (1 | week) + (1 | coach),
                                group_priors, data = df_coach)
```

Here are the four models from this post, after adding the four from [part 1](/pymc3/python/2019/12/08/nfl-4thdown-attempts.html) to our list of `fits`:

```
       model elpd_diff se_diff elpd_loo se_elpd_loo p_loo se_p_loo
       coach       0.0     0.0  -7962.4        50.8  73.9      1.5
  coach_only      -1.4     2.2  -7963.8        50.7  74.4      1.5
 team_season      -9.6     4.7  -7972.0        50.9  80.1      1.5
    combined     -10.2     5.5  -7972.6        50.9  45.0      0.9
      season     -57.1    11.2  -8019.5        50.7  11.7      0.2
        team    -133.8    16.4  -8096.2        50.8  26.9      0.5
        week    -174.5    18.6  -8136.9        50.7  10.8      0.2
    baseline    -176.2    18.8  -8138.5        50.7   2.0      0.1
```

Our two models with **coaches** come out on top, and they're practically tied with each other. In other words, once we know who the head coach is, also knowing the team barely improves our predictions.

The coach model also does better than our **combined** model, by about 10 points of `elpd`. That's a bit less than two standard errors (5.5), so the improvement is modest and not entirely certain. The **team by season** model, on the other hand, does no better than the combined model, even with 352 additional effects. So, if we want to let teams change their approach, coaches seem to be the more useful way to do so.

All four are well ahead of the **season** model, which was our best one in part 1, so combining our groups clearly pays off.

## Did Teams Change Their Decisions?

So far, we've seen that teams go for it more often than they used to. But does that mean coaches are making different decisions? It's also possible that teams simply find themselves in easier situations, for example with more *fourth and shorts*.

To tell these apart, we need to introduce some football knowledge into our model. For each fourth down, we'll look at:
- **Distance**: yards to go
- **Field position**: how far the offense is from the end zone
- **Score**: whether the team is trailing, with the fourth quarter and overtime broken out separately

### Model Building
We'll use the same fourth downs as before, but this time we'll aggregate them by season and situation, instead of by team and week:

``` r
decisions <- fourth_downs |>
  transmute(
    season,
    attempt = play_type %in% c("pass", "run"),
    distance = cut(ydstogo, c(0, 1, 2, 4, 7, Inf), c("1", "2", "3-4", "5-7", "8+")),
    field = cut(yardline_100, c(0, 10, 40, 60, Inf),
                c("opponent 1-10", "opponent 11-40", "midfield", "own side")),
    score = case_when(score_differential >= 0 ~ "tied or leading",
                      qtr >= 4 ~ "trailing, Q4 or OT",
                      TRUE ~ "trailing, Q1-Q3")
  )

situations <- decisions |>
  summarise(n = n(), y = sum(attempt), .by = c(season, distance, field, score)) |>
  mutate(situation = paste(distance, field, score, sep = " | "))

tibble(n_decisions = sum(situations$n), n_attempts = sum(situations$y),
       n_situations = n_distinct(situations$situation), model_rows = nrow(situations))
```

This gives us 60 different situations for each of our 11 seasons. Our model then has an effect for each situation, one for each season, and one for each combination of season and distance. The last one allows the change over time to be different for, say, a fourth and 1 and a fourth and 8.

``` r
situation_fit <- brm(
  y | trials(n) ~ distance + field + score + (1 | situation) + (1 | season) + (1 | season:distance),
  data = situations, family = beta_binomial(),
  prior = c(prior(normal(-1.5, 1), class = Intercept),
            prior(normal(0, 1.5), class = b),
            prior(normal(0, 0.5), class = sd),
            # These rows pool many plays, so allow much larger phi than above
            prior(exponential(0.001), class = phi)),
  chains = 4, iter = 3500, warmup = 1500, seed = SEED,
  control = list(adapt_delta = 0.95), refresh = 0, silent = 2
)
```

Again, the model samples well, with no divergences and a maximum $\hat{R}$ of 1.002. (Since the rows in this dataset are different, we can't compare this model to our earlier ones using LOO.)

### Same Situations, Different Seasons

Now we can ask our model a "what if" question: how often would teams have gone for it if every season had the exact same mix of situations? Any change that's left would then have to come from teams making different decisions, at least as far as distance, field position and score are concerned.

``` r
# Every season paired with every situation
grid <- situations |>
  distinct(distance, field, score, situation) |>
  crossing(season = SEASONS) |>
  left_join(select(situations, season, situation, plays = n), by = c("season", "situation")) |>
  mutate(plays = replace_na(plays, 0), n = 1)

theta <- posterior_epred(situation_fit, newdata = grid)  # draws x grid rows

# Rate for a set of decisions (rows of `grid`) under a given mix of situations
rate_under <- function(rows, mix) {
  w <- mix[grid$situation[rows]]
  drop(theta[, rows, drop = FALSE] %*% (w / sum(w)))
}
situation_mix <- \(rows) tapply(grid$plays[rows], grid$situation[rows], sum)

overall_mix <- situation_mix(seq_len(nrow(grid)))
season_adjusted <- map(SEASONS, \(s) summarise_draws94(rate_under(which(grid$season == s), overall_mix))) |>
  set_names(SEASONS) |>
  list_rbind(names_to = "season") |>
  mutate(season = as.integer(season)) |>
  left_join(summarise(decisions, observed = mean(attempt), .by = season), by = "season")

season_adjusted |> mutate(across(where(is.double), \(x) round(x, 4)))
```

``` r
ggplot(season_adjusted, aes(season)) +
  geom_ribbon(aes(ymin = lower, ymax = upper), fill = "steelblue", alpha = 0.25) +
  geom_line(aes(y = rate), color = "steelblue") +
  geom_point(aes(y = rate), color = "steelblue") +
  geom_point(aes(y = observed), shape = 4) +
  scale_x_continuous(breaks = SEASONS) +
  scale_y_continuous(labels = scales::percent) +
  labs(title = "Fourth down attempt %, same mix of situations every season",
       subtitle = "Adjusted rate with 94% interval; crosses are observed", x = NULL, y = NULL)
```

![Adjusted Fourth Down Attempts](/assets/plots/r-nfl-fourth-down/adjusted_plot-1.png)

We see that the upward trend is still there, but it's not quite as steep. For example, the observed values (crosses) for 2016 through 2019 are all below the adjusted ones, while they're above them since 2020. So, teams did in fact face somewhat easier situations in recent years.

### How Much of the Rise is Decisions?

To put a number on this, we'll compare 2016 to 2019 with the seasons since 2020, and split the difference into a part that's due to decisions and a part that's due to situations:

``` r
before <- which(grid$season < 2020)
after <- which(grid$season >= 2020)
mix_before <- situation_mix(before)
mix_after <- situation_mix(after)

b_b <- rate_under(before, mix_before)
b_a <- rate_under(before, mix_after)
a_b <- rate_under(after, mix_before)
a_a <- rate_under(after, mix_after)

decisions_part <- ((a_b - b_b) + (a_a - b_a)) / 2
situations_part <- ((b_a - b_b) + (a_a - a_b)) / 2

list(`total change (points)` = 100 * (a_a - b_b),
     `from decisions (points)` = 100 * decisions_part,
     `from situations (points)` = 100 * situations_part,
     `share from decisions (%)` = 100 * decisions_part / (a_a - b_b)) |>
  map(summarise_draws94) |>
  list_rbind(names_to = "quantity") |>
  rename(mean = rate) |>
  mutate(across(where(is.double), \(x) round(x, 1)))
```

| `quantity` | `mean` | `lower` | `upper` |
|:---|---:|---:|---:|
| total change (points) | 6.1 | 5.5 | 6.6 |
| from decisions (points) | 4.5 | 3.9 | 5.1 |
| from situations (points) | 1.6 | 1.5 | 1.6 |
| share from decisions (%) | 74.0 | 71.2 | 76.5 |

Of the total increase of about 6 percentage points, 4.5 points, or **about 74%**, come from teams making different decisions. The rest is due to teams facing different situations.

### Where Did Decisions Change the Most?

Lastly, let's look at this by yards to go, again using the same mix of field position and score for every season:

``` r
distance_adjusted <- expand_grid(season = SEASONS, distance = levels(situations$distance)) |>
  mutate(est = map2(season, distance, \(s, d) {
    summarise_draws94(rate_under(which(grid$season == s & grid$distance == d), overall_mix))
  })) |>
  unnest(est) |>
  mutate(distance = factor(distance, levels(situations$distance)))

ggplot(distance_adjusted, aes(season, rate, color = distance, fill = distance)) +
  geom_ribbon(aes(ymin = lower, ymax = upper), alpha = 0.15, color = NA) +
  geom_line() +
  scale_x_continuous(breaks = scales::breaks_pretty()) +
  scale_y_continuous(labels = scales::percent, limits = c(0, NA)) +
  labs(title = "Fourth down attempt % by yards to go",
       subtitle = "Same mix of field position and score every season, with 94% intervals",
       x = NULL, y = NULL, color = "Yards to go", fill = "Yards to go")

distance_adjusted |>
  filter(season %in% c(2016, 2020, max(SEASONS))) |>
  select(season, distance, rate) |>
  pivot_wider(names_from = season, values_from = rate) |>
  mutate(across(where(is.double), \(x) round(x, 3)))
```

![Fourth Down Attempts by Yards to Go](/assets/plots/r-nfl-fourth-down/distance_plot-1.png)

| `distance` | `2016` | `2020` | `2026` |
|:---|---:|---:|---:|
| 1 | 0.467 | 0.645 | 0.685 |
| 2 | 0.204 | 0.337 | 0.372 |
| 3-4 | 0.136 | 0.199 | 0.221 |
| 5-7 | 0.078 | 0.110 | 0.103 |
| 8+ | 0.060 | 0.072 | 0.073 |

The biggest change is on short distances. On **fourth and 1**, teams went for it about 47% of the time in 2016, and about 69% of the time in 2026. On fourth and 2, that number went from about 20% to 37%. With 8 or more yards to go, on the other hand, not much has changed, and teams still almost always kick.

So, it looks like coaches did get the message, at least when there are only a couple of yards to go.

## Further areas of exploration

I hope this was a helpful introduction to modeling with brms. There are clearly a number of interesting avenues to pursue with this dataset. 

For example, our coach model assumes that a coach's approach never changes. As we saw with the Detroit Lions in 2025 and 2026, it might be better to let it drift from one season to the next.

We also only modeled whether teams go for it, not whether they make it. Conversion % has gone up slightly since 2020, but we haven't looked at whether that's more than just chance, or due to teams going for it in different situations. A natural next step would be to model **conversions**, taking the distance into account.

One obvious metric to follow up fourth down conversions is *third* down conversions, as teams that are better on third down will perhaps not get as many chances on fourth and may also not need to be as aggressive when they do get to fourth. 

In addition, Bayesian modeling seems to be well suited to analyze a number of other key NFL stats, such as Passer Rating. If you're interested in another example, I've also written about [modeling field goals](/pymc3/python/2020/01/10/nfl-field-goals-bayes.html).

As always, please [let me know](/about) if you have any comments or questions about this post. 

## Notes

[^nflfastr]: [nflfastR](https://www.nflfastr.com/)

[^waic-loo]: [Practical Bayesian model evaluation using leave-one-out cross-validation and WAIC](https://link.springer.com/article/10.1007%2Fs11222-016-9696-4)

[^interim-coaches]: [The NFL's Interim Coaches Since 2000](https://www.profootballrumors.com/2025/10/the-nfls-interim-coaches-since-2000)
