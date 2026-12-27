---
title:  "Bayesian Modeling of NFL Football Fourth Down Attempts with brms"
date:   2026-12-26 8:00AM
excerpt: "In this post, we'll model a key NFL football stat, Fourth Down Attempts, using Bayesian Modeling and brms."
categories: [r, brms]
permalink: /pymc3/python/2019/12/08/nfl-4thdown-attempts.html
toc: true
toc_label: "What we'll cover"
toc_icon: "football-ball"
toc_sticky: true
comments: true
---

{: .notice--info}
In this post, we'll model a key NFL football statistic, **Fourth Down Attempts** using Bayesian Modeling and brms. 
Hopefully, this will part of a series of posts (and [accompanying notebooks](https://github.com/csherther/nfl-analysis)) on exploring NFL stats using a variety of analytics techniques in the coming months.

## Motivation
I've been looking for a good data science teaching dataset for a while, one that can be used for regression, classification, forecasting and other analytical modeling. The NFL Play-by-Play dataset we'll get to know in more detail below is a great candidate. 

Hopefully, time permitting, over the next few months we'll explore it from a few different angles:
- **Loading and transforming** raw data in BigQuery with **dbt**
- Modeling specific stats, such as *fourth down attempts* or *NFL Passer Ratings* in a **Bayesian** framework (today's is one of those posts)
- Predicting play outcomes, such as pass completions using **non-linear models**, such as Random Forest/GMBs/xgboost
- Modeling drives down field with **survival models**

{: .notice--info}
Please note that this isn't a football or a sports analytics blog. While I attempt to bring as much domain knowledge into any analysis, the point of these posts is to present analytical concepts, not to compete with ESPN.com. Having said that, I'd love your [feedback](/about) on how to improve this analysis if you know your way around football stats.

## What are Fourth Down Attempts and Conversions?

![NFL Fourth Down](/assets/images/nfl-fourth-down.jpg)

{: .notice--info}
Feel free this skip this if you know all about the sportsballs

In American Football, in broad strokes, a team gets 4 tries, known as **"downs"**, at gaining at least 10 yards cumulatively during a drive. When a team gains the required 10 yards, the count resets and they'll try again until the team either reaches the end zone for a touchdown (or is close enough to at least kick a field goal), or fails at gaining the required ground and the ball is turned over to the opposing team, or the clock runs out.

Much is made about a team's ability to convert on the crucial *third* down, which is usually seen as the last down to try for either a run or a pass. The fourth, or last possible down is often seen as too risky to go for a pass or a run, as failure to do so would result in a turnover on the spot. Consequently, many coaches opt to *punt*, i.e. kick the ball, on fourth down to move the opposing team's starting position downfield. And so, one of the most popular sports metaphors was born.

However, there has been much discussion about whether NFL teams are **"going for it"**, as the idiom goes, *often enough*[^fourth-downs]. In fact, the New York Times in 2013 even created a **4th Down Bot**[^nyt-bot] to model the expected value of fourth down attempts by field position, which concluded that most coaches are in fact not aggressive enough on fourth down and, thus, give up their chance at scoring on a drive.


## Getting NFL Play-by-Play Data

To start, I sourced play-by-play data for the 2016 through 2026 regular seasons using the `nflfastR` package for R[^nflfastr].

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

{: .notice--info}
The code for this post is in the [R Markdown file](https://github.com/csherther/nfl-analysis/blob/master/01_nfl_fourth_down_attempts_brms.Rmd) in the Github repo accompanying this series, [https://github.com/csherther/nfl-analysis](https://github.com/csherther/nfl-analysis)

For this post, we'll use these definitions:

- A **fourth down** is a fourth down play where the team ran, passed, punted or tried a field goal. Plays wiped out by a penalty and kneel-downs are left out, because they don't show a choice between those options.
- An **attempt** is a run or a pass. Punts and field goals both count as deciding not to go for it.
- A **conversion** is an attempt that gained a first down or scored a touchdown. Conversion % is the share of attempts that were converted.

### Conforming Team Names
Over the years, NFL teams such as the L.A. Rams and Chargers have moved cities, and thus changed team names. `nflfastR` uses current team names for every season, so relocated teams need no cleanup.

### Training Period - Mid Season

As I'm writing this, we're in week 16 out of 18 for the regular 2026 NFL season, and our data set has games through December 25th, 2026. With most of the regular season behind us, it'd be interesting to see how certain we can be about our analysis of 2026 vs prior years.

## Visual Data Exploration of Fourth Down Attempts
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

overall_rate <- sum(df$y) / sum(df$n)

tibble(last_game = max(plays$game_date), team_weeks = nrow(df),
       fourth_downs = sum(df$n), attempts = sum(df$y), rate = overall_rate,
       conversions = sum(plays$converted), conversion_rate = conversions / attempts)
```

| `last_game` | `team_weeks` | `fourth_downs` | `attempts` | `rate` | `conversions` | `conversion_rate` |
|:---|---:|---:|---:|---:|---:|---:|
| 2026-12-25 | 5733 | 40913 | 7359 | 0.180 | 3903 | 0.530 |

From the plots by **season** below we can see an uptrend in **attempt %**. **Conversion %** rose much less, from about 51% in 2016 to 2019 to about 54% since 2020.

Interestingly, looking at this by **week** in the season, teams seem to be getting more aggressive going for it on fourth down as the season goes on, but they don't appear to get any better at converting those attempts throughout the season.

``` r
raw_rate <- function(group) {
  df |>
    summarise(observed = sum(y) / sum(n), .by = all_of(group)) |>
    arrange(.data[[group]])
}

map(c("season", "week"), \(g) {
  plays |>
    summarise(`Attempt %` = mean(attempt), `Conversion % (of attempts)` = sum(converted) / sum(attempt),
              .by = all_of(g)) |>
    rename(x = all_of(g)) |>
    mutate(group = paste("By", g))
}) |>
  list_rbind() |>
  pivot_longer(c(`Attempt %`, `Conversion % (of attempts)`), names_to = "metric", values_to = "rate") |>
  ggplot(aes(x, rate, color = metric)) +
  geom_line(show.legend = FALSE) +
  geom_point(show.legend = FALSE) +
  facet_grid(metric ~ group, scales = "free") +
  scale_x_continuous(breaks = scales::breaks_pretty()) +
  scale_y_continuous(labels = scales::percent) +
  scale_color_manual(values = c("steelblue", "firebrick")) +
  labs(title = "Observed fourth down attempts and conversions", x = NULL, y = NULL)
```

![NFL Fourth Down Plots by Season and Week](/assets/plots/r-nfl-fourth-down/observed_plot-1.png)

Looking at a heatmap of fourth down attempt % by **teams vs seasons**, we can possibly spot a couple of trends that we'll be confirming. For example, we see higher numbers since 2020. Also, you'll notice that the Philadelphia Eagles (`PHI`) have had higher fourth down attempt percentages in most seasons.

``` r
plays |>
  summarise(rate = mean(attempt), .by = c(season, team)) |>
  ggplot(aes(factor(season), fct_rev(team), fill = rate)) +
  geom_tile(color = "white") +
  geom_text(aes(label = scales::percent(rate, accuracy = 1), color = rate > 0.22), size = 3) +
  scale_fill_distiller(palette = "GnBu", direction = 1, guide = "none") +
  scale_color_manual(values = c("grey20", "white"), guide = "none") +
  scale_x_discrete(position = "top") +
  labs(title = "Fourth down attempt % by season and team", x = NULL, y = NULL) +
  theme(panel.grid = element_blank())
```

![NFL Fourth Down Heatmap](/assets/plots/r-nfl-fourth-down/heatmap_plot-1.png)

So, a few takeaways from our data exploration that are worth analyzing further:
- Attempt % by **season** seems to be increasing
- Teams seem to get more aggressive on fourth down as **week** in the season go by
- Some teams, notably `PHI` seem to be more aggressive than others on fourth down


## Fourth Down Attempts, Bayesian Style


### What is Bayesian Workflow?

For our analysis, we're going to model fourth down attempts and conversions using a Bayesian model:
> A Bayesian model is a statistical model where you use probability to represent all uncertainty within the model, both the uncertainty regarding the output but also the uncertainty regarding the input (aka parameters) to the model. [^bayes-model]

One advantage to a Bayesian model is that it allows us to draw inferences about our data with many fewer data points than a traditional machine learning model would require. If we wanted to model the percentage of fourth down attempts by football season, using summarized season-level data - i.e. in our case 11 data points - would be sufficient to build a usable model. This has important real-world applications, as so many of the more interesting areas of data science are in the small-to-medium data world. 

[If you're interested in learning more about Bayesian modeling, Richard McElreath's book "Statistical Rethinking"[^rethinking] is a great introduction (and beyond) to the topic.]

Moreover, in contrast to many Machine Learning approaches, Bayesian modeling requires us to think harder about the subject we're trying to model in order to understand the nuances and possible pitfalls of our choices better. 

**Andrew Gelman** demonstrates this beautifully in his case study on using *Stan* to model golf putts, "Model building and expansion for golf putting"[^stan-golf], in which he ultimately employs insights from a knowledgeable golfer to build a model from first principles.

I won't go quite as far in this post, mostly for lack of professional football player friends, but I'll follow Andrew's workflow in broad strokes: 

1. **Model building**: in this step we'll build a mathematical model based on what we know about the subject. Here we'll also define, and in the process question our choice of prior distributions for the random variables we're modeling. 
During this step, practitioners often also use *synthetic data* to build their model before introducing observed data to the model which helps verify that the hypothesized generative process works with the model and priors we've chosen. Similarly, checking _prior predictive_ distributions (data generated from our priors) can be very helpful here, particularly for more complex models.

2. **Inference**: we'll use brms and MCMC, specifically the NUTS variant of the Hamiltonian Monte Carlo sampler because of its efficiency and sampling the posterior space

3. **Model Critique**: in this crucial step, we'll make sure our sampler converged and check our posterior distributions for fit and reasonability, checking a few convergence statistics, such as $\hat{R}$ and effective sample sizes.
Since we'll be building multiple models, we'll employ quantitative approaches to gauge our models' fit, using techniques such as leave-one-out cross-validation[^waic-loo].

4. **Model Expansion**: lastly, we'll repeat the process if needed, adding additional variables or levels to our model to better capture the data generating process.

[Schad, Betancourt and Vasishth proposed a more formal set of steps in their paper "Principled Bayesian Workflow"[^bayes-workflow] if you're interested in diving deeper here.]

### Model Data
For all our models, we'll use summarized fourth down play data. Instead of the individual 40,913 fourth down plays in our play-by-play dataset, we will make our life (and our MCMC sampler's life) easier by aggregating those plays by:
- Season
- Week
- Team

With this combination, we'll be able to satisfy our modeling requirements for this post.

For the 11 seasons, at 32 teams with 16 to 17 games each (~14 for 2026), we end up with ~5,700 data points - manageable in size, but rich in information.


### Baseline Model

Let's consider our first question for our dataset: are NFL teams getting more aggressive in "going for it" on fourth down? To try to answer this question, let's think of the **generative process** for fourth down attempts, denoted by $y$. In simple terms, it's a factor of the number of fourth downs a team has over a season, let's use $X$,  and a latent, i.e. unknown, propensity to "go for it", $\theta$

$$y = \theta * X$$

This setup is strikingly similar to a classic coin flip example, where the coin has an unknown bias that we'd like to to estimate. You could easily imagine a coach flipping his lucky coin every time the team faces a fourth down to determine whether to punt or to go for it.

Canonically, coin flip outcomes can be modeled using a *Binomial* distribution, and the process of flipping a coin is often modeling using a *Beta-Binomial* model. In such a model, a *Beta* distribution is used to model the coin's bias (i.e. the latent proportion of heads vs tails) and a *Binomial* distribution is used to model the outcomes of `n` coin flips given this latent bias. 


$$\mu \sim Normal(-1.5, 1)$$

$$\theta = logit^{-1}(\mu)$$

$$\phi \sim Exponential(0.01)$$

$$y \sim BetaBinomial(n,\ \theta\phi,\ (1 - \theta)\phi)$$

I've written previously about *Beta-Binomial* models and their extension, *Dirichlet-Multinomials* in [Dice, Polls & Dirichlet Multinomials](/python/pymc3/2018/11/27/dice-polls-dirichlet-multinomial.html).

#### Model Building
As a baseline model, let's set up a simple *Beta-Binomial* model to gauge the latent bias towards "going for it" across *all* seasons, weeks and teams. This is also known as a *pooled* or *fully-pooled* model, since we're combining information across all of our groups. Chris Fonnesbeck wrote a great post, "A Primer on Bayesian Methods for Multilevel Modeling"[^multi-primer], for the PyMC docs that I recommend reading for more on this.

``` r
base_priors <- c(prior(normal(-1.5, 1), class = Intercept),
                 prior(exponential(0.01), class = phi))
group_priors <- c(base_priors, prior(normal(0, 0.5), class = sd))

fit_attempts <- function(formula, priors) {
  brm(formula, data = df, family = beta_binomial(), prior = priors,
      chains = 4, iter = 3500, warmup = 1500, seed = SEED,
      control = list(adapt_delta = 0.95), refresh = 0, silent = 2)
}
```

``` r
fits <- list(
  baseline = fit_attempts(y | trials(n) ~ 1, base_priors),
  season   = fit_attempts(y | trials(n) ~ 1 + (1 | season), group_priors),
  team     = fit_attempts(y | trials(n) ~ 1 + (1 | team), group_priors),
  week     = fit_attempts(y | trials(n) ~ 1 + (1 | week), group_priors),
  combined = fit_attempts(y | trials(n) ~ 1 + (1 | season) + (1 | team) + (1 | week), group_priors)
)
```

As you can see, brms gives us a straightforward way to express the mathematical notation above in R. The group models, which we'll get to below, are a single formula: `y | trials(n) ~ 1 + (1 | season)`. The baseline drops the group term, and the combined model includes all three groups.

A quick overview of this  model:
- The **number of fourth down attempts** `y` are modeled with a $BetaBinomial$ likelihood
- The **number of fourth down tries** are provided as an input, `n`
- The latent bias/probability of "going for it" on fourth down, `theta` is modeled on the log-odds scale with a $Normal$ prior.
This really is our parameter of interest, the posterior distribution of which we'd like to recover through our model.
- `phi` handles extra variation between team-weeks: the smaller it is, the more the counts vary beyond a plain Binomial.

#### Inference
brms runs inference via MCMC for us when we fit the models. Afterwards, we want `max_rhat` near 1, no divergences, and effective sample sizes in the thousands.

``` r
diagnostics <- function(fit) {
  s <- posterior::summarise_draws(as_draws_df(fit), "rhat", "ess_bulk", "ess_tail")
  tibble(max_rhat = max(s$rhat, na.rm = TRUE),
         min_ess_bulk = min(s$ess_bulk, na.rm = TRUE),
         min_ess_tail = min(s$ess_tail, na.rm = TRUE),
         divergences = sum(subset(nuts_params(fit), Parameter == "divergent__")$Value))
}

map(fits, diagnostics) |> list_rbind(names_to = "model")
```

| `model` | `max_rhat` | `min_ess_bulk` | `min_ess_tail` | `divergences` |
|:---|---:|---:|---:|---:|
| baseline | 1.001 | 3579 | 3853 | 0 |
| season | 1.003 | 1056 | 1673 | 0 |
| team | 1.002 | 1768 | 3219 | 0 |
| week | 1.003 | 1589 | 2002 | 0 |
| combined | 1.003 | 1422 | 2055 | 0 |

#### Model Critique 
After sampling via MCMC/Nuts, we can now take a look at the posterior of $theta$.

``` r
fits$baseline |>
  epred_draws(tibble(n = 1)) |>
  ungroup() |>
  mean_hdci(theta = .epred, .width = 0.94) |>
  select(theta, .lower, .upper)
```

| `theta` | `.lower` | `.upper` |
|---:|---:|---:|
| 0.1790 | 0.1749 | 0.1830 |

We see that our baseline model estimates that between `17.5%` and `18.3%` of fourth downs result in a fourth down attempt. This is estimated across all seasons, teams and weeks.

This indicates that our baseline model **doesn't really cover the variability** of this metric from season to season and team to team very well. 2025's average of > 23% for fourth down attempt % isn't even in the 94% HDI (Highest Density Interval). Similarly, the Philadelphia Eagles' (`PHI`) fourth down attempt % of `29%` in 2022 would be far out in the tails of this distribution and an outlier in this model.

Thus, while this baseline model converges and samples well, it only models the "average" combination of season, team and week and fails to model the nuances and heterogeneity of our dataset adequately.

### Season Model

#### Model Building/Expansion

For our next model, an **expansion** of our baseline model, we'll use the same data, but we'll estimate Fourth Down Attempt % by **Season**, which we'll model in a **hierarchical** model. Thus, we will estimate individual posteriors for each season, while also (partially) pooling data across all seasons. 

This ability to *partially* pool data is one of the strengths of Bayesian modeling and allows us to draw strong inferences from small datasets.

We'll use a **Beta-Binomial** likelihood again, to account for the higher dispersion in fourth down attempts across seasons, teams and weeks.

Thus, we end up with a formulation like this, for each of our models for seasons, teams and weeks.

$$
\begin{aligned}
\mu &\sim Normal(-1.5, 1) \\
\sigma &\sim HalfNormal(0.5) \\
\theta_g &= logit^{-1}(\mu + u_g), \quad u_g \sim Normal(0, \sigma) \\
\phi &\sim Exponential(0.01) \\
y_i &\sim BetaBinomial(n_i,\ \theta_{g[i]}\phi,\ (1 - \theta_{g[i]})\phi)
\end{aligned}
$$

Or, expressed in brms:

``` r
y | trials(n) ~ 1 + (1 | season)
```

#### Inference

After sampling using MCMC/Nuts, we again check our trace for any signs of misbehaved chains, and spot no issues or divergences:

``` r
plot(fits$season, ask = FALSE)
```

![Season Model Traceplot](/assets/plots/r-nfl-fourth-down/trace_plot-1.png)

#### Model Critique
Plotting the posteriors for `theta` for each season, we can see how this model nicely captures the range for each season:

``` r
estimates <- function(fit, group) {
  raw_rate(group) |>
    mutate(n = 1) |>
    add_epred_draws(fit) |>
    group_by(.data[[group]], observed) |>
    mean_hdci(theta = .epred, .width = 0.94) |>
    ungroup() |>
    select(all_of(group), observed, theta, .lower, .upper)
}

plot_estimates <- function(est, group, sort = FALSE) {
  est <- est |> mutate(label = factor(.data[[group]]))
  est <- if (sort) mutate(est, label = fct_reorder(label, theta)) else mutate(est, label = fct_rev(label))
  ggplot(est, aes(theta, label)) +
    geom_vline(xintercept = overall_rate, linetype = "dashed", color = "grey50") +
    geom_pointrange(aes(xmin = .lower, xmax = .upper), color = "steelblue", size = 0.3) +
    geom_point(aes(x = observed), shape = 4) +
    scale_x_continuous(labels = scales::percent) +
    labs(title = paste("Fourth down attempt % by", group),
         subtitle = "Dashed line: overall rate", x = NULL, y = NULL)
}
```

``` r
season_est <- estimates(fits$season, "season")
plot_estimates(season_est, "season")
season_est |> mutate(across(where(is.double) & !season, \(x) round(x, 4)))
```

![Season Model Estimates](/assets/plots/r-nfl-fourth-down/season_plot-1.png)

| `season` | `observed` | `theta` | `.lower` | `.upper` |
|---:|---:|---:|---:|---:|
| 2016 | 0.1276 | 0.1299 | 0.1187 | 0.1408 |
| 2017 | 0.1236 | 0.1252 | 0.1145 | 0.1361 |
| 2018 | 0.1482 | 0.1484 | 0.1366 | 0.1602 |
| 2019 | 0.1619 | 0.1620 | 0.1506 | 0.1748 |
| 2020 | 0.1915 | 0.1909 | 0.1771 | 0.2038 |
| 2021 | 0.2085 | 0.2057 | 0.1925 | 0.2191 |
| 2022 | 0.1875 | 0.1851 | 0.1728 | 0.1977 |
| 2023 | 0.1959 | 0.1943 | 0.1820 | 0.2070 |
| 2024 | 0.1997 | 0.1985 | 0.1848 | 0.2111 |
| 2025 | 0.2325 | 0.2294 | 0.2155 | 0.2430 |
| 2026 | 0.2026 | 0.2016 | 0.1870 | 0.2160 |

Dots are posterior means with 94% HDIs. Crosses are the observed rates, so the gap between the two is the shrinkage.

We see that the seasons since 2020 are clearly separated from 2016 to 2018.

Interestingly, we don't observe a lot of **shrinkage** of estimates towards the mean (an effect/benefit of partial pooling) for those season further away from the group. This is likely a result of strong evidence at the season level overwhelming our priors.

However, we can see *some* evidence of shrinkage in the plot above. We notice that the posterior means for `theta` for both 2021 and 2025 are slightly *lower* than the observed values, while the low observed value for 2017 is below its posterior estimate - this is likely an effect of our model pooling information across seasons and adjusting estimates for those seasons accordingly. 

### Team Model
Moving on this our second model **expansion**. This time, we'll follow the same approach we used for **seasons**, but *pool* our data by **team**.
So, instead of 11 priors for `theta`, we have 32, thus allowing us to estimate posteriors for each team, based on all 11 seasons of weekly team level summary data.

We'll skip the traceplot for the post and go straight to looking at posteriors.

#### Model Critique

Plotting `theta` by team shows that aside from a few teams, most notably the Seattle Seahawks (`SEA`) and the Philadelphia Eagles (`PHI`), most teams hover around the ~18% overall rate:

``` r
team_est <- estimates(fits$team, "team")
plot_estimates(team_est, "team", sort = TRUE)
```

![Team Model Estimates](/assets/plots/r-nfl-fourth-down/team_plot-1.png)

Again, we don't observe a lot of **shrinkage** of estimates towards the mean for most teams, but we do note it for the stronger and weaker teams.

### Weekly Model
For our last model expansion, we'll look at whether being earlier or later in the season affects how aggressive teams are on fourth down.

Thus, for this model, we set up 18 priors for `theta`, again partially pooled.

#### Model Critique

`sd` tells us how much seasons, teams and weeks differ from each other, on the log-odds scale. The combined model estimates each spread while accounting for the other two.

``` r
map(fits[-1], \(f) {
  posterior_summary(f, variable = c("b_Intercept", "^sd_", "phi"), regex = TRUE,
                    probs = c(0.03, 0.97)) |>
    as_tibble(rownames = "parameter")
}) |>
  list_rbind(names_to = "model") |>
  mutate(across(where(is.double), \(x) round(x, 3)))
```

| `model` | `parameter` | `Estimate` | `Est.Error` | `Q3` | `Q97` |
|:---|:---|---:|---:|---:|---:|
| season | b_Intercept | -1.537 | 0.085 | -1.697 | -1.376 |
| season | sd_season__Intercept | 0.271 | 0.069 | 0.174 | 0.426 |
| season | phi | 32.971 | 3.769 | 26.819 | 40.852 |
| team | b_Intercept | -1.532 | 0.032 | -1.591 | -1.473 |
| team | sd_team__Intercept | 0.160 | 0.026 | 0.115 | 0.215 |
| team | phi | 29.106 | 3.043 | 24.071 | 35.415 |
| week | b_Intercept | -1.521 | 0.021 | -1.561 | -1.480 |
| week | sd_week__Intercept | 0.060 | 0.027 | 0.010 | 0.114 |
| week | phi | 26.268 | 2.513 | 22.095 | 31.434 |
| combined | b_Intercept | -1.550 | 0.090 | -1.727 | -1.380 |
| combined | sd_season__Intercept | 0.269 | 0.068 | 0.173 | 0.425 |
| combined | sd_team__Intercept | 0.162 | 0.027 | 0.118 | 0.218 |
| combined | sd_week__Intercept | 0.053 | 0.024 | 0.008 | 0.101 |
| combined | phi | 38.804 | 5.210 | 30.479 | 50.134 |

The `sd` for weeks is smaller than for seasons and teams, suggesting lower variability from week to week.

### Weekly Trend Model

To check whether the upward trend we saw by **week** is quantifiable, let's set up a quick linear model. If there is in fact a positive trend in fourth attempt % as the weeks progress, we should be able to estimate a positive slope/coefficient for *week* as a regressor.

The regular season grew from 17 to 18 weeks in 2021, so week 18 only appears in recent seasons, when teams were already more aggressive. A season in progress is also missing its last weeks. The trend model therefore includes season, so the slope compares weeks within the same season.

``` r
trend <- fit_attempts(y | trials(n) ~ 1 + week + (1 | season),
                      c(group_priors, prior(normal(0, 0.1), class = b)))
```

This is not a particularly complex model, nor does it need to be. We just want to estimate a simple slope parameter to confirm whether there is a positive relationship between `week` and the % of fourth downs attempted.

After sampling with MCMC/Nuts, we get the following estimates, with the slope converted to percentage points per week:

``` r
diagnostics(trend)

# Rates for an average season
weeks <- tibble(week = seq_len(max(df$week)), n = 1)
trend_draws <- weeks |> add_epred_draws(trend, re_formula = NA) |> ungroup()

# Average change per week, in percentage points
trend_draws |>
  filter(week %in% range(week)) |>
  arrange(week) |>
  summarise(points_per_week = 100 * (last(.epred) - first(.epred)) / (max(week) - min(week)), .by = .draw) |>
  summarise(mean = mean(points_per_week),
            lower = quantile(points_per_week, 0.03),
            upper = quantile(points_per_week, 0.97),
            prob_positive = mean(points_per_week > 0))
```

| `max_rhat` | `min_ess_bulk` | `min_ess_tail` | `divergences` |
|---:|---:|---:|---:|
| 1.005 | 1159 | 1602 | 0 |

| `mean` | `lower` | `upper` | `prob_positive` |
|---:|---:|---:|---:|
| 0.185 | 0.106 | 0.265 | 1 |

We'll notice that the posterior for our slope, while small, is positive across the 94% interval. This implies that there is an average increase of fourth downs attempted of about `0.18` percentage points per week.

Plotting the combined model's estimates by *week*, along with the trend from this model, we get visual confirmation of the upward trend. It's also a nice check that we get sensible results from both models.

``` r
week_est <- weeks |>
  add_epred_draws(fits$combined, re_formula = ~ (1 | week)) |>
  group_by(week) |>
  mean_hdci(theta = .epred, .width = 0.94)

trend_draws |>
  summarise(rate = mean(.epred), lower = quantile(.epred, 0.03), upper = quantile(.epred, 0.97),
            .by = week) |>
  ggplot(aes(week)) +
  geom_ribbon(aes(ymin = lower, ymax = upper), fill = "steelblue", alpha = 0.25) +
  geom_line(aes(y = rate), color = "steelblue") +
  geom_point(aes(y = theta), data = week_est) +
  scale_y_continuous(labels = scales::percent) +
  labs(title = "Fourth down attempt % by week, average season",
       subtitle = "Trend with 94% interval; dots are the combined model's week estimates",
       x = "Week of season", y = NULL)
```

![Weekly Model Trend](/assets/plots/r-nfl-fourth-down/trend_plot-1.png)

### Model Evaluation and Comparison

While we've learned a lot about our data, and Bayesian model by building 5 separate models (from the same dataset, modeling the same outcome variable), we may have to pick one of the models. For example, if we wanted to predict fourth down attempts, we want to chose the model that best captures our data generating process.

In Bayesian modeling, there are a number of techniques and metrics to quantify model performance and to compare models.

brms has some of the most effective approaches built in.
For example, leave-one-out cross-validation, or LOO, is a method for
>estimating pointwise out-of-sample prediction accuracy from a fitted Bayesian model using the log-likelihood evaluated at the posterior simulations of the parameter values.[^waic-loo]

Higher values of `elpd` are better, thus, for predictive accuracy, we would favor our **combined** model:

``` r
fits <- map(fits, \(f) add_criterion(f, "loo"))
comparison <- loo_compare(map(fits, \(f) f$criteria$loo))
print(comparison, simplify = FALSE)
```

```
     model elpd_diff se_diff elpd_loo se_elpd_loo p_loo se_p_loo
  combined       0.0     0.0  -7967.1        50.9  45.4      0.9
    season     -46.4     9.8  -8013.5        50.7  11.6      0.2
      team    -123.7    15.6  -8090.9        50.8  26.9      0.5
      week    -163.8    17.9  -8130.9        50.7  10.9      0.2
  baseline    -165.8    18.1  -8132.9        50.7   2.0      0.1
```

It's also good to see that our baseline model scores the worst of the five, confirming our initial take that the fully pooled model fails to capture our data well.


## Further areas of exploration

I hope this was a helpful introduction to modeling with brms. There are clearly a number of interesting avenues to pursue with this dataset. 

As alluded to earlier, another way to expand on these models would be to introduce more domain knowledge about fourth down attempts in the model, similar to how Andrew Gelman introduced progressively more putting domain knowledge in the post referenced above.

We kept it very simple in our models so far, focusing mostly on one group/predictor at a time. Natural areas of model expansion would be to introduce other variables, or potentially create additional levels of hierarchy in our multi-level models.

One obvious metric to follow up fourth down conversion conversion is *third* down conversions, as teams that are better on third down will perhaps not get as many chances on fourth and may also not need to be as aggressive when they do get to fourth. 

In addition, Bayesian modeling seems to be well suited to analyze a number of other key NFL stats, such as Passer Rating, which we'll be taking a look at in a future post.

As always, please [let me know](/about) if you have any comments or questions about this post. 

## Notes

[^fourth-downs]: [NFL teams are getting smarter, and better, on fourth downs](https://profootballtalk.nbcsports.com/2018/11/24/nfl-teams-are-getting-smarter-and-better-on-fourth-downs/)

[^nflfastr]: [nflfastR](https://www.nflfastr.com/)

[^bayes-model]: [What exactly is a Bayesian model?](https://stats.stackexchange.com/questions/129017/what-exactly-is-a-bayesian-model)

[^nyt-bot]: [New  York Times 4th Down Bot](http://www.nytimes.com/newsgraphics/2013/11/28/fourth-downs/post.html) (sadly, the accompanying Twitter account seems to have stopped posting some time in 2017...)

[^rethinking]: [Statistical Rethinking: A Bayesian Course with Examples in R and Stan](https://xcelab.net/rm/statistical-rethinking/)

[^stan-golf]: [Model building and expansion for golf putting](https://mc-stan.org/users/documentation/case-studies/golf.html)

[^bayes-workflow]: [Towards A Principled Bayesian Workflow](https://betanalpha.github.io/assets/case_studies/principled_bayesian_workflow.html) and also the related paper, [Toward a principled Bayesian workflow in cognitive science](https://arxiv.org/abs/1904.12765), as well as [Visualization in Bayesian workflow](https://arxiv.org/abs/1709.01449)

[^waic-loo]: [Practical Bayesian model evaluation using leave-one-out cross-validation and WAIC](https://link.springer.com/article/10.1007%2Fs11222-016-9696-4)

[^multi-primer]: [A Primer on Bayesian Methods for Multilevel Modeling](https://www.pymc.io/projects/examples/en/latest/generalized_linear_models/multilevel_modeling.html)

