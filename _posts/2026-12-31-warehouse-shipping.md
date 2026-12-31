---
title:  "Optimizing Shipping from Two Warehouses with PuLP and HiGHS"
date:   2026-12-31 8:00AM
excerpt: "In this post, we'll use linear and integer programming in Python to decide which warehouse should ship each order, and how much inventory to hold on each coast."
categories: [python, optimization]
toc: true
toc_label: "What we'll cover"
toc_icon: "box"
toc_sticky: true
---

{: .notice--info}
In this post, we'll take a look at a classic **optimization** problem: shipping eCommerce orders from two warehouses. We'll use PuLP and HiGHS in Python to decide which warehouse should ship each item in each order. We'll then use a second model to decide how much inventory to hold in each warehouse.

## Two Warehouses, Many Orders

Suppose we run an online store with one warehouse on the West Coast and one on the East Coast. For every order that comes in, we'd like to do three things:

- fill the entire order
- deliver it on time
- spend as little as possible on shipping

For a single order this is easy enough. If a customer in California orders a t-shirt, we ship it from the West Coast. It gets more complicated once orders have several items, and one of the warehouses starts running out of some of them. If we only have the t-shirt on the West Coast and the matching hat on the East Coast, do we send two packages and pay for shipping twice? Or do we send both from the East Coast, if there's a t-shirt there as well, even though it takes longer? And what if that was the last t-shirt there, and the next customer lives in New York?

Since all orders draw from the same inventory, we can't decide on one order without affecting the others, so we'll let a solver look at all of them together. We'll build two models, one for each of these questions:

1. **Order assignment:** given the inventory we have today, which warehouse should ship each item in each order?
2. **Inventory placement:** how many units of each item should we hold in each warehouse, before we know what customers will order?

## Modelers and Solvers

Most of the posts on this blog are about estimating something we don't know. Here, we know (or assume) all of the costs, and we're looking for the best decision among a very large number of possible ones.

To do this in Python, we need two pieces:

- A **modeler**, which lets us write down the problem in terms of variables, costs and constraints. We'll use PuLP[^pulp].
- A **solver**, which finds the best solution. We'll use HiGHS[^highs], which is open source and handles both linear programs and mixed-integer programs, i.e. problems in which some of the variables have to be whole numbers.

If you've used PyMC or brms, this will look familiar, since there we also describe a model and leave the algorithm to the library.

``` shell
pip install pulp highspy pandas
```

Note that the code in this post uses PuLP 4, which creates variables a bit differently than earlier versions.

## Shipping Rates

All of the orders, rates and inventory levels in this post are made up, so please don't read the dollar amounts as a forecast for a real business.

Each package costs a fixed fee plus a rate per pound. Both depend on the **lane**, which is the usual shipping term for a route from an origin to a destination, here from one of our warehouses to a customer's region:

| `region` | `share of orders` | `West Coast: fee` | `West Coast: per lb` | `West Coast: days` | `East Coast: fee` | `East Coast: per lb` | `East Coast: days` |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Pacific | 25% | 6.00 | 0.40 | 2 | 9.00 | 1.10 | 5 |
| Mountain | 10% | 6.50 | 0.55 | 2 | 8.00 | 0.90 | 4 |
| Central | 25% | 8.00 | 0.85 | 4 | 7.00 | 0.60 | 3 |
| Atlantic | 40% | 9.00 | 1.10 | 5 | 6.00 | 0.40 | 2 |

For example, a 10 lb package from the West Coast warehouse to a Pacific customer costs \\$6.00 + 10 × \\$0.40 = \\$10.00 and arrives in two days. The same package to an Atlantic customer costs \\$20.00 and takes five days.

We also need to put a price on bad service, since otherwise the cheapest solution would be to not ship anything at all. We promise delivery within three days, and we'll use these penalties:

- **\\$5** for each package that arrives late
- **\\$50** for each unit that we fail to ship

With these numbers, the model will spend up to \\$5 more to get a package there on time, and up to \\$50 more to ship a unit it would otherwise leave out. For a real store, we'd have to work out what late deliveries and lost sales actually cost us.

In Python, we'll keep all of this in a few constants, and call the two warehouses `West` and `East` for short:

``` python
import pandas as pd
import pulp as pl

WAREHOUSES = ["West", "East"]

# (fixed fee per package in $, $ per pound, delivery days)
LANES = {
    ("West", "Pacific"): (6.0, 0.40, 2), ("East", "Pacific"): (9.0, 1.10, 5),
    ("West", "Mountain"): (6.5, 0.55, 2), ("East", "Mountain"): (8.0, 0.90, 4),
    ("West", "Central"): (8.0, 0.85, 4), ("East", "Central"): (7.0, 0.60, 3),
    ("West", "Atlantic"): (9.0, 1.10, 5), ("East", "Atlantic"): (6.0, 0.40, 2),
}

PROMISED_DAYS = 3
LATE_PENALTY = 5.0  # $ per package arriving after the promised days
UNFILLED_PENALTY = 50.0  # $ per unit we fail to ship
```

## Which Warehouse Should Ship Each Order?

Let's simulate 300 orders for a store with 12 SKUs. Each order has one to four SKUs, with one to three units of each. The first few rows of `df_order_lines` look like this, with one row for each SKU in each order:

```
|   | order | region   | sku   | units | weight |
|---|-------|----------|-------|-------|--------|
| 0 | O0001 | Pacific  | SKU07 | 1     | 0.5    |
| 1 | O0001 | Pacific  | SKU02 | 3     | 1.0    |
| 2 | O0001 | Pacific  | SKU04 | 1     | 0.5    |
| 3 | O0002 | Atlantic | SKU04 | 1     | 0.5    |
| 4 | O0003 | Central  | SKU01 | 1     | 2.0    |
```

A second table, `df_inventory`, has the number of units in each warehouse:

```
| sku   | West | East |
|-------|------|------|
| SKU01 | 36   | 79   |
| SKU02 | 62   | 34   |
| SKU03 | 54   | 64   |
| SKU04 | 52   | 54   |
| SKU05 | 25   | 60   |
```

In total, customers ordered 1,172 units and we have 1,231 units on hand. However, the inventory is unevenly divided between the two coasts, and we're a few units short on some of the SKUs.

### The Model

In math terms, we'll use $o$ for an order, $s$ for a SKU and $w$ for a warehouse. For each order, the model chooses:

- $q_{osw}$: how many units of each SKU each warehouse ships
- $y_{ow}$: whether a warehouse sends a package for this order (1) or not (0)
- $u_{os}$: how many units we leave unfilled

We want to minimize our total cost:

$$
\min \ \sum_{o,w} (f_{ow} + l_{ow})\, y_{ow} + \sum_{o,s,w} r_{ow}\, k_s\, q_{osw} + \sum_{o,s} p\, u_{os}
$$

The three sums are the cost of sending packages, the cost of the weight we ship, and the penalty for unfilled units. Here, $f_{ow}$ is the fixed fee and $r_{ow}$ the rate per pound from warehouse $w$ to the region of order $o$, and $k_s$ is the weight of one unit in pounds. The late penalty $l_{ow}$ is \\$5 if that lane takes more than three days and 0 otherwise, and $p$ is the \\$50 penalty for an unfilled unit.

The model has to respect three constraints, where $d_{os}$ is the number of units ordered and $I_{sw}$ is the number of units in inventory:

$$
\begin{aligned}
\sum_w q_{osw} + u_{os} &= d_{os} && \text{every unit is either shipped or unfilled} \\
q_{osw} &\le d_{os}\, y_{ow} && \text{units only ship if we pay for a package} \\
\sum_o q_{osw} &\le I_{sw} && \text{we can't ship more than we have}
\end{aligned}
$$

The second constraint discourages split shipments. If $y_{ow}$ is 0, it forces the number of units from that warehouse to be 0 as well. To ship anything at all, the model has to set $y_{ow}$ to 1 and pay the fixed fee, so an order that ships from both warehouses pays that fee twice.

The third constraint adds up the units over all orders. If we had unlimited inventory we could drop it, and solve each order by itself.

### The Model in PuLP

The PuLP code follows the math fairly closely. First, we set up our three sets of variables:

``` python
model = pl.LpProblem("order_assignment", pl.LpMinimize)

order_region = dict(zip(df_order_lines["order"], df_order_lines["region"]))
lines = list(df_order_lines.itertuples())
line_ids = list(df_order_lines.index)

# 1 if this warehouse sends a package for this order, else 0
package = model.add_variable_dicts("package", (list(order_region), WAREHOUSES), cat="Binary")

# whole units each warehouse ships for each order line
shipped = model.add_variable_dicts("shipped", (line_ids, WAREHOUSES), lowBound=0, cat="Integer")

# units of each order line that nobody ships
unfilled = model.add_variable_dicts("unfilled", line_ids, lowBound=0)
```

Next, we collect all of our costs in a list, and add their sum to the model:

``` python
costs = []

# The fixed fee for each package, plus a penalty if the lane is too slow
for order, region in order_region.items():
    for warehouse in WAREHOUSES:
        fee, _, days = LANES[warehouse, region]
        late_penalty = LATE_PENALTY if days > PROMISED_DAYS else 0
        costs.append((fee + late_penalty) * package[order][warehouse])

for line in lines:
    # The weight we ship, at the rate per pound for that lane
    for warehouse in WAREHOUSES:
        _, rate, _ = LANES[warehouse, line.region]
        costs.append(rate * line.weight * shipped[line.Index][warehouse])

    # The penalty for every unit we fail to ship
    costs.append(UNFILLED_PENALTY * unfilled[line.Index])

model += pl.lpSum(costs)
```

PuLP uses `+=` for both the objective and the constraints. An expression without a comparison, like the one above, becomes the objective, while expressions with `==`, `<=` or `>=` become constraints:

``` python
for line in lines:
    # Every unit ordered is either shipped or left unfilled
    model += pl.lpSum(shipped[line.Index].values()) + unfilled[line.Index] == line.units

    # Units can only leave a warehouse if we pay for a package from it
    for warehouse in WAREHOUSES:
        model += shipped[line.Index][warehouse] <= line.units * package[line.order][warehouse]

# A warehouse can't ship more of a SKU than it has
for warehouse in WAREHOUSES:
    for sku, df_sku_lines in df_order_lines.groupby("sku"):
        available = int(df_inventory.loc[sku, warehouse])
        model += pl.lpSum(shipped[line_id][warehouse] for line_id in df_sku_lines.index) <= available

result = model.solve(pl.HiGHS(msg=False, timeLimit=60, gapRel=1e-4))
print(f"{result.status_str}: ${result.objective:,.2f}")
```
```
Optimal: $3,710.40
```

This model has 2,625 variables, and HiGHS solves it in about a second. `Optimal` means that the solver has shown that no other assignment can be cheaper by more than 0.01%, which is the tolerance we set with `gapRel`.

### Comparison to a Simple Rule

As a baseline, we'll use a simple rule. We go through the orders one at a time, and ship each item from the warehouse that's faster for that customer. We only use the other warehouse once the first one runs out. Let's call this rule *nearest first*:

| | `Nearest first` | `Optimized` |
|:---|---:|---:|
| Shipping cost | \\$3,631 | \\$3,200 |
| Packages | 348 | 297 |
| Split orders | 49 | 2 |
| Late packages | 54 | 32 |
| Orders with nothing shipped | 1 | 5 |
| Units filled | 99.4% | 99.4% |
| Total including penalties | \\$4,251 | \\$3,710 |

We see that the optimized assignment lowers our shipping cost by about 12%, from \\$3,631 to \\$3,200. It only splits 2 orders, compared to 49 with our simple rule, and sends 32 late packages instead of 54. Both ship the same number of units.

Let's look at a single order to see where these savings come from. Order `O0188` goes to a customer in the Atlantic region, and has one unit of `SKU02` (1 lb) and two units of `SKU09` (5 lbs each):

| | `Nearest first` | `Optimized` |
|:---|:---|:---|
| Shipped from West Coast | 1 × `SKU02` | |
| Shipped from East Coast | 2 × `SKU09` | 1 × `SKU02`, 2 × `SKU09` |
| Shipping cost | \\$20.10 | \\$10.40 |
| Late penalty | \\$5.00 | |

By the time our simple rule gets to this order, earlier orders have already taken all of the `SKU02` units on the East Coast. So, it sends a single 1 lb item across the country, in its own package, and that package arrives late. The solver looks at all 300 orders at the same time, so it can keep a unit of `SKU02` on the East Coast for this order, and fill one of the others from the West Coast.

Some orders also get more expensive. Among the 289 orders that receive the same number of units either way, 49 cost less than with our simple rule, 22 cost more, and 218 cost the same. The solver accepts a more expensive shipment for some orders, if that saves more money on others.

Note that *nearest first* looks at each item by itself, and never checks if the other warehouse could ship the entire order in one package. A better rule would close some of this gap, so we shouldn't expect to save 12% compared to a well-run fulfillment operation. The number also depends on the orders we simulate: with three other sets of random orders, we save between 10% and 15%.

### Orders With Nothing Shipped

We also notice that five orders receive nothing at all in the optimized version, compared to one with the simple rule.

Both versions leave seven units unfilled, because we don't have those units in either warehouse. The solver puts most of these missing units into a few small orders, since it saves the package fee if it doesn't ship those orders at all. Our costs only count the number of unfilled units, and not how many customers receive nothing.

If we'd rather send every customer at least something, we could add a penalty for each order without a package.

## How Much Inventory Should Each Warehouse Hold?

So far, we've taken our inventory as given. If the East Coast warehouse is out of an item, all the model can do is ship it across the country or leave it unfilled. Let's now decide how much to hold in each warehouse.

We have to choose our inventory *before* we know what customers will order, so we'll use simulation. We'll generate 100 possible weeks of orders, in which both the number of orders and the popularity of each SKU in each region vary at random, and then look for the one set of inventory levels that gives us the lowest average cost across all 100 weeks.

This is known as a **two-stage stochastic program**[^stochastic]:

- **First stage:** choose the inventory levels, which are the same in every week.
- **Second stage:** once we see the orders for a week, choose how to ship them. This can be different in each week.

We also charge \\$3 per week for each unit we hold. Without this charge, holding more units would cost nothing, and the model could fill both warehouses to capacity.

### Adding 100 Weeks to One Model

The code is very similar to our first model, repeated for each week. There are two differences: the inventory is now a variable, and we let `package` be any number between 0 and 1, instead of either 0 or 1.

``` python
HOLDING_COST = 3.0  # $ per unit held, per week
CAPACITY = {"West": 1200, "East": 1200}  # units each warehouse can hold

model = pl.LpProblem("inventory_placement", pl.LpMinimize)

# First stage: units of each SKU to hold in each warehouse, the same in every week
inventory_level = model.add_variable_dict("inventory", (WAREHOUSES, skus), lowBound=0)

shipping_costs = []

# Second stage: how to ship the orders of each simulated week
for week, df_week_lines in enumerate(train_weeks):
    order_region = dict(zip(df_week_lines["order"], df_week_lines["region"]))
    line_ids = list(df_week_lines.index)

    package = model.add_variable_dict(f"package{week}", (list(order_region), WAREHOUSES), 0, 1)
    shipped = model.add_variable_dict(f"shipped{week}", (line_ids, WAREHOUSES), 0)
    unfilled = model.add_variable_dict(f"unfilled{week}", line_ids, 0)

    for order, region in order_region.items():
        for warehouse in WAREHOUSES:
            fee, _, days = LANES[warehouse, region]
            late_penalty = LATE_PENALTY if days > PROMISED_DAYS else 0
            shipping_costs.append((fee + late_penalty) * package[order, warehouse])

    for line in df_week_lines.itertuples():
        units_shipped = pl.lpSum(shipped[line.Index, warehouse] for warehouse in WAREHOUSES)
        model += units_shipped + unfilled[line.Index] == line.units
        shipping_costs.append(UNFILLED_PENALTY * unfilled[line.Index])

        for warehouse in WAREHOUSES:
            _, rate, _ = LANES[warehouse, line.region]
            model += shipped[line.Index, warehouse] <= line.units * package[line.order, warehouse]
            shipping_costs.append(rate * line.weight * shipped[line.Index, warehouse])

    # Every week has to work with the same inventory levels, which is what connects the weeks
    for sku, df_sku_lines in df_week_lines.groupby("sku"):
        for warehouse in WAREHOUSES:
            units_needed = pl.lpSum(shipped[line_id, warehouse] for line_id in df_sku_lines.index)
            model += units_needed <= inventory_level[warehouse, sku]

for warehouse in WAREHOUSES:
    model += pl.lpSum(inventory_level[warehouse, sku] for sku in skus) <= CAPACITY[warehouse]

# Minimize the holding cost plus the average shipping and penalty costs per week
holding_cost = HOLDING_COST * pl.lpSum(inventory_level.values())
model += holding_cost + pl.lpSum(shipping_costs) / len(train_weeks)

result = model.solve(pl.HiGHS(msg=False, timeLimit=600))
```

Allowing a fraction of a package turns this into a **linear program**, without any whole number variables, which HiGHS solves in 5 to 10 seconds even with 100 weeks of orders. It also means that the model slightly underestimates what it costs to split an order, so we'll go back to whole packages when we test the inventory levels.

### Recommended Inventory

The model recommends holding 626 units on the West Coast and 1,070 on the East Coast. Let's compare how each SKU is divided with where its customers are. We'll define West Coast demand as all units ordered from the Pacific and Mountain regions, which the West Coast warehouse reaches faster:

![Recommended West Coast Share of Inventory vs Demand by SKU](/assets/plots/warehouse-shipping/inventory-split.png)

We notice that the recommended inventory stays close to regional demand for all of our SKUs. The largest gap is for `SKU01`, where the West Coast warehouse holds 28% of the inventory for 22% of the demand.

For SKUs with mostly East Coast demand, the West Coast warehouse tends to hold a bit more than its share of demand. A likely reason is that sales in the smaller region vary more from week to week, relative to their average, so that region needs a proportionally larger buffer.

### Testing on New Weeks

The model has seen all 100 of these weeks, so for a fair test we'll simulate another 20 weeks, and compare three ways to divide our inventory:

- **50/50:** divide each SKU evenly between the two warehouses
- **By region:** divide each SKU by its share of West Coast and East Coast demand
- **Optimized:** use the inventory levels from our model

All three hold the same total number of units of each SKU, so we're only comparing *where* we hold them. In each case, we then ship the orders with our first model, using whole packages. Here are the averages per week:

| | `50/50` | `By region` | `Optimized` |
|:---|---:|---:|---:|
| Shipping cost | \\$3,239 | \\$3,162 | \\$3,157 |
| Late packages | 20.0 | 5.8 | 5.2 |
| Units filled | 99.2% | 99.2% | 99.2% |
| Total including penalties and holding cost | \\$8,959 | \\$8,811 | \\$8,803 |

And here are the savings in each of the 20 weeks:

![Weekly Savings from the Optimized Inventory Levels](/assets/plots/warehouse-shipping/weekly-savings.png)

Compared to an even split, our optimized inventory saves about \\$156 per week, and it's cheaper in all 20 weeks. About half of that is lower shipping cost, and most of the rest comes from having about 15 fewer late packages per week.

Compared to dividing the inventory by region, however, we only save about \\$8 per week, on a total of roughly \\$8,800. That's about 0.1%, and the optimized version is only cheaper in 14 of the 20 weeks. When we repeat this with two other sets of simulated weeks, the average savings are about \\$1 and \\$9 per week.

So, at least for two warehouses and these shipping rates, dividing each SKU by where its customers are gets us nearly the same cost as the optimized version, and we could calculate that split with a simple `GROUP BY` in SQL.

Keep in mind that both of the simple rules use the total number of units for each SKU from our model. We haven't tested how much we save by choosing those totals with a model instead of, say, a simple average of past sales.

## Further areas of exploration

There are a number of ways we could take this further:

- Our first model assumes that we know **all orders at once**, as we would for a daily batch. It doesn't hold back any inventory for orders that might come in tomorrow.
- It only combines items **within one order**. If the same customer orders twice in one day, we'd have to group those orders first.
- The second model plans **a single week**. It doesn't know about reordering, supplier lead times, or moving inventory between the two warehouses.
- With **more than two warehouses**, several of them might be close to the same customers, and the simple regional split may not do as well.

To use this with real data, we'd replace the simulated orders with our order history, and the `LANES` with our carrier's actual rates. We'd also need our own numbers for the penalties and the holding cost.

As always, please [let me know](/about) if you have any comments or questions about this post.

## Notes

[^pulp]: [PuLP](https://coin-or.github.io/pulp/), a linear and mixed-integer programming modeler for Python

[^highs]: [HiGHS](https://highs.dev/), open source software for linear, mixed-integer and quadratic programming

[^stochastic]: [Stochastic programming on Wikipedia](https://en.wikipedia.org/wiki/Stochastic_programming)
