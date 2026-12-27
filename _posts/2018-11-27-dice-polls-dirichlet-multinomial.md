---
title:  "Dice, Polls & Dirichlet Multinomials"
date:   2026-12-26 10:00AM
excerpt: "We explore a few applications of the Dirichlet Multinomial distribution using brms."
categories: [r, brms]
permalink: /python/pymc3/2018/11/27/dice-polls-dirichlet-multinomial.html
toc: true
toc_label: "What we'll cover"
toc_icon: "dice"
toc_sticky: true
---
{: .notice--info}
This post was updated in December 2026 to use R and [brms](https://paulbuerkner.com/brms/). You can find the [R Markdown file on Github](https://github.com/csherther/rstan/blob/master/dice_polls_dirichlet_multinomial_brms.Rmd), and the original PyMC3 version is available as a [Jupyter Notebook on Github](http://nbviewer.jupyter.org/github/csherther/public/blob/master/Dirichlet%20Multinomial%20Example.ipynb). 

As part of a longer term project to learn Bayesian Statistics, I'm currently reading [Bayesian Data Analysis, 3rd Edition](http://www.stat.columbia.edu/~gelman/book/) by Andrew Gelman, John Carlin, Hal Stern, David Dunson, Aki Vehtari, and Donald Rubin, commonly known as **BDA3**.
Although I've been using Bayesian statistics and probabilistic programming languages, like [PyMC3](https://docs.pymc.io/), in projects for the last year or so, this book forces me to go beyond a pure practitioner's approach to modeling, while still delivering very practical value.

Below are a few takeaways from the earlier chapters in the book I found interesting. They are meant to hopefully inspire others to learn about Bayesian statistics, without trying to be overly formal about the math. If something doesn't look 100% to the trained mathematicians in the room, please let me know, or just squint a little harder. ;)

We'll cover:
- Some common **conjugate distributions**
- An example of the **Dirichlet-Multinomial** distribution using dice rolls
- Two examples involving **polling data** from BDA3

## Conjugate Distributions
In Chapter 2 of the book, the authors introduce several choices for prior probability distributions, along with the concept of **conjugate distributions** in section 2.4. 

From [Wikipedia](https://en.wikipedia.org/wiki/Conjugate_prior)
> In Bayesian probability theory, if the posterior distributions p(θ \| x) are in the same probability distribution family as the prior probability distribution p(θ), the prior and posterior are then called conjugate distributions, and the prior is called a conjugate prior for the likelihood function

John Cook has this helpful diagram on his [website](https://www.johndcook.com/blog/conjugate_prior_diagram/) that shows some common families of conjugate distributions:

![conjugate prior diagram](https://www.johndcook.com/conjugate_prior_diagram.png)

Conjugate distributions are a very important concept in probability theory, owing to a large degree to some nice mathematical properties that make computing the posteriors more tractable. Even with increasingly better computational tools, such as MCMC, models based on conjugate distributions are advantageous.

### Beta-Binomial
One of the better known examples of conjugate distributions is the [Beta-Binomial](https://www.statisticshowto.com/beta-binomial-distribution/) distribution, which is often used to model series of coin flips (the ever present topic in posts about probability). 

While the _Binomial_ distribution represents the probability of success in a series of Bernoulli trials, the _Beta_ distribution here represents the prior probability distribution of the probability of success for each trial. 

Thus, the probability $p$ of a coin landing on _head_ is modeled to be _Beta_ distributed (with parameters $\alpha$ and $\beta$), while the likelihood of _heads_ and _tails_ is assumed to follow a _Binomial_ distribution with parameters $n$ (representing the number of flips) and the _Beta_-distributed $p$, thus creating the link.

$$p \sim Beta(\alpha, \beta)$$

$$y \sim Binomial(n, p)$$

### Gamma-Poisson
Another often-used conjugate distribution is the _Gamma-Poisson_ distribution, so named because the rate parameter $\lambda$ that parameterizes the _Poisson_ distribution is modeled as a _Gamma_ distribution:

$$\lambda \sim Gamma(k, \theta)$$

$$y \sim Poisson(\lambda)$$

While the discrete _Poisson_ distribution is often used in applications of count data, such as store customers, eCommerce orders, website visits, the _Gamma_ distribution serves as a useful distribution to model the rate at which these events occur ($\lambda$), since the _Gamma_ distribution models positive continuous values only, but is otherwise quite flexible in its parameterization:

![gamma distribution](https://upload.wikimedia.org/wikipedia/commons/e/e6/Gamma_distribution_pdf.svg)

This distribution is also known as the [Negative-Binomial distribution](https://en.wikipedia.org/wiki/Negative_binomial_distribution#Gamma%E2%80%93Poisson_mixture), which we can think of as a _mixture_ of Poisson distributions.

If you find this confusing, you're not alone, and maybe you'll start to appreciate why so often we try to approximate things using the good old Normal distribution...

### Dirichlet-Multinomial
A perhaps even more interesting yet seemingly less talked-about example of conjugate distributions is the [Dirichlet-Multinomial](https://en.wikipedia.org/wiki/Dirichlet-multinomial_distribution) distribution, introduced in chapter 3 of BDA3. 

One way to think about the _Dirichlet-Multinomial_ distribution is that while the _Multinomial_ (i.e. multiple choices) distribution is a generalization of the _Binomial_ distribution (i.e. binary choice), the _Dirichlet_ distribution is a generalization of the _Beta_ distribution. 
That is, while the _Beta_ distribution models the probability of a _single_ probability $p$, the _Dirichlet_ models the probabilities of _multiple_, mutually exclusive choices, parameterized by $a$ which is referred to as the _concentration_ parameter and represents the weights for each choice (we'll see more on that later). 

In other words, think of **coins** for the _Beta-Binomial_ distribution and **dice** for the _Dirichlet-Multinomial_ distribution.

$$\theta \sim Dirichlet(a)$$

$$y \sim Multinomial(n, \theta)$$

In the wild, we might encounter the _Dirichlet_ distribution these days often in the context of topic modeling in natural language processing, where it's commonly used as part of a [Latent Dirichlet Allocation](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) (or LDA) model, which is a fancy way of saying we're trying to figure out the probability of an article belonging to a certain topic given its content.

However, for our purposes, let's look at the _Dirichlet-Multinomial_ in the context of simple multiple choices, and let's start by throwing dice as a motivating example:

For this post, we'll use a few R libraries, along with the `ipsum_rc` theme from the `hrbrthemes` package:

``` r
library(tidyverse)
library(brms)
library(tidybayes)
library(bayesplot)
library(hrbrthemes)

# Setting the plotting themes to use the ipsum_rc theme from HBR
theme_set(hrbrthemes::theme_ipsum_rc())
bayesplot_theme_set(hrbrthemes::theme_ipsum_rc())

options(mc.cores = 4)
SEED <- 42
```

## Throwing Dice

Let's first create some data representing 122 rolls of a six-sided die, where $p$ represents the expected probability for each side of a fair die, i.e. $1/6$

``` r
y <- c(20, 21, 17, 19, 17, 28)
k <- length(y)
p <- 1 / k
n <- sum(y)

c(n = n, p = p)
```

```
##           n           p 
## 122.0000000   0.1666667
```

Just looking at a simple bar plot of the data, we suspect that we might not be dealing with a fair die! 

``` r
tibble(side = factor(1:k), rolls = y) |>
  ggplot(aes(x = side, y = rolls, fill = side)) +
  geom_col(show.legend = FALSE) +
  labs(x = "Side", y = "# Rolls", title = "Rolls by Side")
```

![dice results](/assets/plots/r-dirichlet-multinomial/dice_bar_plot-1.png)

However, students of Bayesian statistics that we are, we'd like to go further and quantify our uncertainty in the fairness of the die and calculate the probability that someone slipped us loaded dice.

Let's set up a simple model in brms that not only calculates the posterior probability for $\theta$ (i.e. the probability for each side of the die), but also estimates the die's bias for returning a $6$. 
We'll calculate the bias from the posterior draws of $\theta$, once we've fit the model.

For the prior on $\theta$, we'll assume a non-informative _Uniform_ distribution, by initializing the _Dirichlet_ prior with a series of 1s for the parameter $a$, one for each of the $k$ possible outcomes. This is similar to initializing a _Beta_ distribution as $Beta(1, 1)$, which corresponds to the _Uniform_ distribution (more on this [here](https://en.wikipedia.org/wiki/Beta_distribution#Bayes'_prior_probability_(Beta(1,1)))).

brms doesn't have a _Dirichlet_ prior for the probabilities in its `multinomial` family, but we can get exactly the same model from two standard results:

- Independent _Poisson_ counts with rates $\lambda_i$, given their total, follow a _Multinomial_ distribution with $\theta_i = \lambda_i / \sum_j \lambda_j$
- If the rates have independent $Gamma(1, b)$ priors with the same $b$, then $\theta$ has a $Dirichlet(1, \ldots, 1)$ prior

So we fit one _Poisson_ rate per side, and divide each by the sum of the rates to get $\theta$:

$$\lambda_i \sim Gamma(1, 0.01)$$

$$y_i \sim Poisson(\lambda_i)$$

$$\theta_i = \frac{\lambda_i}{\sum_j \lambda_j}$$

The value of $b$ makes no difference to $\theta$, as long as it's the same for every side. With the identity link, the coefficients are the rates themselves.

``` r
dice <- tibble(side = factor(1:k), rolls = y)

dice
```

```
## # A tibble: 6 × 2
##   side  rolls
##   <fct> <dbl>
## 1 1        20
## 2 2        21
## 3 3        17
## 4 4        19
## 5 5        17
## 6 6        28
```

Let's draw 1,000 samples per chain from the joint posterior:

``` r
# initializes the Dirichlet distribution with a uniform prior:
uniform_dirichlet <- prior(gamma(1, 0.01), class = b, lb = 0)

dice_model <- brm(
  rolls ~ 0 + side,
  data = dice, family = poisson(link = "identity"),
  prior = uniform_dirichlet,
  chains = 4, iter = 2000, warmup = 1000, seed = SEED, refresh = 0, silent = 2
)
```

``` r
dice_draws <- dice_model |>
  gather_draws(`b_.*`, regex = TRUE) |>
  ungroup() |>
  mutate(side = factor(str_remove(.variable, "b_side"))) |>
  mutate(theta = .value / sum(.value), .by = .draw) |>
  # Since side 6 holds the posterior probability of rolling a 6
  # we'll compare this to the reference value p = 1/6
  mutate(bias = theta - p)

six_bias <- filter(dice_draws, side == 6)
```

A quick look at the sampler diagnostics, to make sure the model converged smoothly:

``` r
check_model <- function(model, draws, ...) {
  np <- nuts_params(model)
  cat("Divergences:", sum(np$Value[np$Parameter == "divergent__"]))

  draws |>
    select(.chain, .iteration, .draw, theta, ...) |>
    pivot_wider(names_from = c(...), values_from = theta, names_prefix = "theta_") |>
    posterior::as_draws_df() |>
    posterior::summarise_draws("mean", "sd", ~posterior::quantile2(.x, c(0.025, 0.975)), "rhat", "ess_bulk", "ess_tail")
}

check_model(dice_model, dice_draws, side)
```

```
## Divergences: 0
```

```
## # A tibble: 6 × 8
##   variable  mean     sd   q2.5 q97.5  rhat ess_bulk ess_tail
##   <chr>    <dbl>  <dbl>  <dbl> <dbl> <dbl>    <dbl>    <dbl>
## 1 theta_1  0.164 0.0313 0.107  0.230  1.00    5815.    3031.
## 2 theta_2  0.172 0.0332 0.112  0.242  1.00    6335.    3058.
## 3 theta_3  0.141 0.0303 0.0884 0.206  1.00    5555.    3107.
## 4 theta_4  0.156 0.0329 0.0977 0.225  1.00    5564.    2851.
## 5 theta_5  0.141 0.0303 0.0865 0.205  1.00    5502.    2913.
## 6 theta_6  0.226 0.0361 0.159  0.300  1.00    6065.    3242.
```

From the traceplot, we can already see that one of the $\theta$ posteriors isn't in line with the rest:

``` r
# draws: one row per draw with the columns panel, category and value
plot_trace <- function(draws, title, legend = "") {
  theme_panels <- theme(plot.margin = margin(5, 10, 5, 10), panel.spacing = unit(1, "lines"))
  colors <- scale_color_discrete(limits = levels(draws$category), name = legend)

  density <- ggplot(draws, aes(value, color = category)) +
    geom_density(show.legend = FALSE) +
    facet_wrap(~panel, ncol = 1, scales = "free") +
    scale_y_continuous(labels = NULL) +
    labs(x = "", y = "", title = title) +
    colors + theme_panels

  trace <- ggplot(draws, aes(.iteration, value, color = category, group = interaction(category, .chain))) +
    geom_line(alpha = 0.5, linewidth = 0.2) +
    facet_wrap(~panel, ncol = 1, scales = "free") +
    guides(color = guide_legend(override.aes = list(alpha = 1, linewidth = 1))) +
    labs(x = "", y = "", title = " ") +
    colors + theme_panels

  bayesplot_grid(density, trace, grid_args = list(ncol = 2, widths = c(1, 1.2)))
}
```

``` r
bind_rows(
  theta = transmute(dice_draws, .chain, .iteration, category = side, value = theta),
  six_bias = transmute(six_bias, .chain, .iteration, category = side, value = bias),
  .id = "panel"
) |>
  mutate(panel = fct_inorder(panel)) |>
  plot_trace(title = "Dice Model", legend = "Side")
```

![dice traceplot](/assets/plots/r-dirichlet-multinomial/dice_trace_plot-1.png)

We'll plot the posterior distributions for each $\theta$ and compare it to our reference value $p$ to see if the 95% HPD (Highest Posterior Density) interval includes $p = 1/6$. The dot is the mean, the black bar is the HPD interval, and the blue area is the part of the posterior above the reference value.

``` r
# draws: one row per draw with the columns panel and value
plot_posterior <- function(draws, ref_val, title, ...) {
  draws_summary <- draws |>
    summarise(mean = mean(value), low = hdci(value, .width = 0.95)[1], high = hdci(value, .width = 0.95)[2],
              below = mean(value < ref_val), .by = panel) |>
    mutate(label = sprintf("mean = %.3f\n95%% HPD %.3f to %.3f\n%.1f%% < %.3g < %.1f%%",
                           mean, low, high, 100 * below, ref_val, 100 * (1 - below)))

  ggplot(draws, aes(x = value)) +
    stat_halfeye(aes(fill = after_stat(x > ref_val)), point_interval = mean_hdci, .width = 0.95,
                 show.legend = FALSE) +
    geom_vline(xintercept = ref_val, color = "red", alpha = 0.6, linewidth = 0.8, linetype = "dashed") +
    geom_text(data = draws_summary, aes(x = Inf, y = 1.35, label = label), hjust = 1, vjust = 1,
              family = "Roboto Condensed", size = 3.5, lineheight = 1) +
    scale_fill_manual(values = c("gray80", "skyblue")) +
    scale_y_continuous(labels = NULL, breaks = NULL) +
    facet_wrap(~panel, ...) +
    labs(x = "", y = "", title = title)
}
```

``` r
dice_draws |>
  transmute(panel = side, value = theta) |>
  plot_posterior(ref_val = p, title = "Probability of Each Side", ncol = 3)
```

![dice posterior plots](/assets/plots/r-dirichlet-multinomial/dice_posterior_plot-1.png)

We can clearly see that the HPD for the posterior probability for rolling a $6$ barely includes the value we'd expect from a fair die.

To be more precise, let's plot the probability of our die being biased towards $6$, by comparing $\theta_6$ to $p$

``` r
six_bias |>
  transmute(panel = "six_bias", value = bias) |>
  plot_posterior(ref_val = 0, title = "Bias Towards 6")
```

![six bias posterior plot](/assets/plots/r-dirichlet-multinomial/six_bias_plot-1.png)

Lastly, we can calculate the probability that the die is biased towards $6$ by calculating the density to the right of our reference line at $0$:

``` r
six_bias_perc <- mean(six_bias$bias > 0)

cat(sprintf("P(Six is biased) = %.2f%%", 100 * six_bias_perc))
```

```
## P(Six is biased) = 96.05%
```

Thus, there's a better than 95% chance that our die is biased towards $6$. Better get some new dice...!

## Polling #1

Let's turn our review of the Dirichlet-Multinomial distribution to another example, concerning polling data. 

In section 3.4 of BDA3 on multivariate models and, specifically, the section on _Multinomial Models for Categorical Data_, the authors include a slightly dated example of polling data in the 1988 Presidential race between George H.W. Bush and Michael Dukakis.

**Spoiler alert** for those not following politics back then: Bush won by a huge margin. Since 1988, no candidate in a Presidential election has managed to equal or surpass Bush's share of the electoral or popular vote.

![election results 1988](/assets/plots/dirichlet-multinomial/election_results.png)

(Image credit: https://commons.wikimedia.org/wiki/File:ElectoralCollege1988-Large.png)

Anyway, back to the data problem! Here's the setup:

- 1,447 likely voters were surveyed about their preferences in the upcoming presidential election
- Their responses were:
    - Bush: 727
    - Dukakis: 583
    - Other: 137
- What is the probability that more people will vote for Bush over Dukakis?
    - i.e. what is the difference in support for the two major candidates?

We set up the data, where $k$ represents the number of choices the respondents had:

``` r
y <- c(bush = 727, dukakis = 583, other = 137)
n <- sum(y)
k <- length(y)

c(n = n, k = k)
```

```
##    n    k 
## 1447    3
```

We, again, set up a simple Dirichlet-Multinomial model and use the posterior draws to calculate the value of interest - the difference in probability of respondents for Bush vs. Dukakis.

``` r
polling <- tibble(candidate = factor(names(y), levels = names(y)), responses = y)

polling_model <- brm(
  responses ~ 0 + candidate,
  data = polling, family = poisson(link = "identity"),
  prior = uniform_dirichlet,
  chains = 4, iter = 2000, warmup = 1000, seed = SEED, refresh = 0, silent = 2
)
```

``` r
polling_draws <- polling_model |>
  gather_draws(`b_.*`, regex = TRUE) |>
  ungroup() |>
  mutate(candidate = factor(str_remove(.variable, "b_candidate"), levels = names(y))) |>
  mutate(theta = .value / sum(.value), .by = .draw)

bush_dukakis_diff <- polling_draws |>
  select(.chain, .iteration, .draw, candidate, theta) |>
  pivot_wider(names_from = candidate, values_from = theta) |>
  mutate(diff = bush - dukakis)

check_model(polling_model, polling_draws, candidate)
```

```
## Divergences: 0
```

```
## # A tibble: 3 × 8
##   variable        mean      sd   q2.5 q97.5  rhat ess_bulk ess_tail
##   <chr>          <dbl>   <dbl>  <dbl> <dbl> <dbl>    <dbl>    <dbl>
## 1 theta_bush    0.502  0.0128  0.477  0.527 1.000    3972.    2825.
## 2 theta_dukakis 0.403  0.0126  0.378  0.429 1.00     3912.    2701.
## 3 theta_other   0.0952 0.00777 0.0802 0.111 1.000    3834.    2982.
```

``` r
bind_rows(
  theta = transmute(polling_draws, .chain, .iteration, category = candidate, value = theta),
  bush_dukakis_diff = transmute(bush_dukakis_diff, .chain, .iteration, category = "difference", value = diff),
  .id = "panel"
) |>
  mutate(panel = fct_inorder(panel), category = fct_inorder(category)) |>
  plot_trace(title = "Polling Model")
```

![polling 1 traceplot](/assets/plots/r-dirichlet-multinomial/polling_trace_plot-1.png)

Looking at the % difference between respondents for Bush vs Dukakis, we can see that most of the density is greater than 0%, signifying a strong advantage for Bush in this poll.

We've also fit a $Beta$ distribution to this data via `MASS::fitdistr`, and we can see that the posterior of the difference of the 2 $\theta$ values fits a _Beta_ distribution very nicely (which is not too surprising given the properties of the Dirichlet distribution as a multivariate generalization of the _Beta_ distribution, although strictly speaking only the individual $\theta$ values are _Beta_ distributed, and the fit for their difference is an approximation). Since a difference between two probabilities can be anywhere from -1 to 1, we rescale it to 0 to 1 for the fit.

``` r
beta_fit <- MASS::fitdistr((bush_dukakis_diff$diff + 1) / 2, "beta",
                           start = list(shape1 = 100, shape2 = 100), lower = 1)$estimate

ggplot(bush_dukakis_diff, aes(x = diff)) +
  geom_histogram(aes(y = after_stat(density)), bins = 20, fill = "skyblue") +
  geom_function(fun = \(x) dbeta((x + 1) / 2, beta_fit[1], beta_fit[2]) / 2, xlim = c(0, 0.2)) +
  geom_vline(xintercept = 0, color = "red", alpha = 0.6, linewidth = 0.8, linetype = "dashed") +
  scale_x_continuous(labels = scales::label_percent()) +
  labs(x = "% Difference", y = "Density", title = "% Difference Bush vs Dukakis",
       subtitle = "with fitted Beta distribution")
```

![bush dukakis difference](/assets/plots/r-dirichlet-multinomial/bush_dukakis_plot-1.png)

Percentage of samples with `bush_dukakis_diff > 0`:

``` r
bush_dukakis_diff_perc <- mean(bush_dukakis_diff$diff > 0)

cat(sprintf("P(More Responses for Bush) = %.0f%%", 100 * bush_dukakis_diff_perc))
```

```
## P(More Responses for Bush) = 100%
```

## Polling #2

As an extension to the previous model, the authors of BDA include an exercise in chapter 3.10 (Exercise 2) that presents us with polling data from the 1988 Presidential race, taking _before_ and _after_ one of the debates.

>  Comparison of two multinomial observations: on September 25, 1988, the evening of a
presidential campaign debate, ABC News conducted a survey of registered voters in the
United States; 639 persons were polled before the debate, and 639 different persons were
polled after. The results are displayed in Table 3.2. Assume the surveys are independent
simple random samples from the population of registered voters. Model the data with
two different multinomial distributions. For $j = 1, 2$, let $\alpha_j$ be the proportion of voters
who preferred Bush, out of those who had a preference for either Bush or Dukakis at
the time of survey $j$. Plot a histogram of the posterior density for $\alpha_2 − \alpha_1$. What is the
posterior probability that there was a shift toward Bush?

Let's copy the data from the exercise and model the problem as a probabilistic model, again using brms:

``` r
data <- tribble(
  ~candidate, ~pre, ~post,
  "bush",      294,   288,
  "dukakis",   307,   332,
  "other",      38,    19
)

data
```

```
## # A tibble: 3 × 3
##   candidate   pre  post
##   <chr>     <dbl> <dbl>
## 1 bush        294   288
## 2 dukakis     307   332
## 3 other        38    19
```

Convert to 2x3 matrix:

``` r
y <- t(as.matrix(data[c("pre", "post")]))
colnames(y) <- data$candidate
y
```

```
##      bush dukakis other
## pre   294     307    38
## post  288     332    19
```

Number of respondents in each survey:

``` r
n <- rowSums(y)
n
```

```
##  pre post 
##  639  639
```

For this model, we'll need to set up the priors slightly differently. Instead of 1 set of thetas, we need 2, one for each survey (pre/post debate).
To do that without creating specific pre/post versions of each variable, we'll use one row per survey and candidate, and the interaction `debate:candidate` as the predictor. That gives us 6 rates, which we'll divide by their sum within each survey.

``` r
debates <- data |>
  pivot_longer(c(pre, post), names_to = "debate", values_to = "responses") |>
  mutate(debate = factor(debate, levels = c("pre", "post")),
         candidate = factor(candidate, levels = data$candidate))
debate_formula <- bf(responses ~ 0 + debate:candidate)

debates
```

```
## # A tibble: 6 × 3
##   candidate debate responses
##   <fct>     <fct>      <dbl>
## 1 bush      pre          294
## 2 bush      post         288
## 3 dukakis   pre          307
## 4 dukakis   post         332
## 5 other     pre           38
## 6 other     post          19
```

For models with multiple dimensions, it's always good to check the shapes of the various inputs before sampling. `Y` holds the responses, and `X` has one column for each of the 6 rates:

``` r
make_standata(debate_formula, data = debates, family = poisson(link = "identity"))[c("Y", "X")] |>
  map(dim) |>
  str()
```

```
## List of 2
##  $ Y: int 6
##  $ X: int [1:2] 6 6
```

Let's sample with a slightly higher number of draws and warmup iterations:

``` r
polling_model_debates <- brm(
  debate_formula,
  data = debates, family = poisson(link = "identity"),
  prior = uniform_dirichlet,
  chains = 4, iter = 4500, warmup = 1500, seed = SEED, refresh = 0, silent = 2
)
```

``` r
debate_draws <- polling_model_debates |>
  gather_draws(`b_.*`, regex = TRUE) |>
  ungroup() |>
  mutate(debate = factor(str_extract(.variable, "pre|post"), levels = c("pre", "post")),
         candidate = factor(str_extract(.variable, "bush|dukakis|other"), levels = data$candidate)) |>
  # This creates a separate Dirichlet distribution for each debate
  # where sum of probabilities across candidates = 100% for each debate
  mutate(theta = .value / sum(.value), .by = c(.draw, debate))

# get the "Bush" theta for each debate as a share of the 2 major candidates
bush_pref <- debate_draws |>
  select(.chain, .iteration, .draw, debate, candidate, theta) |>
  pivot_wider(names_from = candidate, values_from = theta) |>
  mutate(bush_pref = bush / (bush + dukakis))

# to calculate probability that support for Bush shifted from the pre to the post debate survey
bush_shift <- bush_pref |>
  select(.chain, .iteration, .draw, debate, bush_pref) |>
  pivot_wider(names_from = debate, values_from = bush_pref) |>
  mutate(bush_shift = post - pre)

check_model(polling_model_debates, debate_draws, debate, candidate)
```

```
## Divergences: 0
```

```
## # A tibble: 6 × 8
##   variable             mean      sd   q2.5  q97.5  rhat ess_bulk ess_tail
##   <chr>               <dbl>   <dbl>  <dbl>  <dbl> <dbl>    <dbl>    <dbl>
## 1 theta_pre_bush     0.459  0.0196  0.421  0.498  1.00    17068.    9612.
## 2 theta_post_bush    0.450  0.0199  0.410  0.490  1.000   15458.    8970.
## 3 theta_pre_dukakis  0.480  0.0199  0.441  0.519  1.00    17131.    9099.
## 4 theta_post_dukakis 0.519  0.0199  0.479  0.558  1.00    15910.    8731.
## 5 theta_pre_other    0.0608 0.00946 0.0434 0.0803 1.00    17774.    8996.
## 6 theta_post_other   0.0312 0.00674 0.0194 0.0457 1.00    16891.    9032.
```

A quick look at the traceplot to make sure the model converged smoothly:

``` r
bind_rows(
  theta = transmute(debate_draws, .chain, .iteration, category = str_c(candidate, " (", debate, ")"), value = theta),
  bush_pref = transmute(bush_pref, .chain, .iteration, category = str_c("bush (", debate, ")"), value = bush_pref),
  bush_shift = transmute(bush_shift, .chain, .iteration, category = "shift", value = bush_shift),
  .id = "panel"
) |>
  mutate(panel = fct_inorder(panel), category = fct_inorder(category)) |>
  plot_trace(title = "Debate Model")
```

![polling traceplot](/assets/plots/r-dirichlet-multinomial/debate_trace_plot-1.png)

Let's take a look at the means of the posteriors for `theta`, indicating the % of support for each candidate pre & post debate:

``` r
debate_draws |>
  summarise(theta = mean(theta), .by = c(debate, candidate)) |>
  pivot_wider(names_from = candidate, values_from = theta)
```

```
## # A tibble: 2 × 4
##   debate  bush dukakis  other
##   <fct>  <dbl>   <dbl>  <dbl>
## 1 pre    0.459   0.480 0.0608
## 2 post   0.450   0.519 0.0312
```

Just from the means, we can see that the number of Bush supporters has likely decreased post debate from 48.9% to 46.5% (as a % of supporters of the 2 major candidates):

``` r
summarise(bush_pref, bush_pref = mean(bush_pref), .by = debate)
```

```
## # A tibble: 2 × 2
##   debate bush_pref
##   <fct>      <dbl>
## 1 pre        0.489
## 2 post       0.465
```

Let's compare the results visually, by plotting the posterior distributions of the pre/post debate values for % responses for Bush and the posterior for pre/post difference in Bush supporters:

``` r
ggplot(bush_pref, aes(x = bush_pref, color = debate)) +
  geom_density(key_glyph = "path") +
  scale_x_continuous(labels = scales::label_percent()) +
  scale_color_discrete(labels = c(pre = "Pre-Debate", post = "Post-Debate"), name = "") +
  labs(x = "% Responses", y = "Density", title = "% Responses for Bush vs Dukakis")
```

![pre post debate posterior](/assets/plots/r-dirichlet-multinomial/bush_pref_plot-1.png)

``` r
ggplot(bush_shift, aes(x = bush_shift)) +
  geom_histogram(aes(y = after_stat(density)), bins = 50, fill = "skyblue") +
  geom_density() +
  geom_vline(xintercept = 0, color = "red", alpha = 0.6, linewidth = 0.8, linetype = "dashed") +
  scale_x_continuous(labels = scales::label_percent()) +
  labs(x = "% Shift", y = "Density", title = "% Shift Pre/Post Debate")
```

![bush shift posterior](/assets/plots/r-dirichlet-multinomial/bush_shift_plot-1.png)

From the second plot, we can already see that a large portion of the posterior density is below 0, but let's be precise and actually calculate the probability that support shifted _towards_ Bush after the debate:

``` r
perc_shift <- mean(bush_shift$bush_shift > 0)

cat(sprintf("P(Shift Towards Bush) = %.1f%%", 100 * perc_shift))
```

```
## P(Shift Towards Bush) = 20.1%
```

While that was a sort of roundabout way to show that Bush lost support during the September debate, hopefully this illustrated the flexibility and robustness of probabilistic models (and brms).

If you have any thoughts or feedback on this post, please let me know!

{: .notice--info}
This post is also available as an [R Markdown file on Github](https://github.com/csherther/rstan/blob/master/dice_polls_dirichlet_multinomial_brms.Rmd). The original PyMC3 version is available as a [Jupyter Notebook on Github](http://nbviewer.jupyter.org/github/csherther/public/blob/master/Dirichlet%20Multinomial%20Example.ipynb).
