# JUSTIFICATION — which route, and why

## 1. What was held identical

I wrote three functions: bellman_backup (value iteration's lookahead), epsilon_greedy and q_update. 
Everything else was supplied: the shop, score_policy, the three drivers and compare_strategies. Both checks passed (check_bellman_backup and check_q_learning). 
They test that the backup matches three small cases (one computed from the shop's own rules), that epsilon_greedy only picks orders that fit, and that q_update changes one entry the way the equation says. 
They do not test whether Q-learning converges, whether the step size is good, or whether it works at any budget. Parts 3 and 4 measure that.

The same for all three routes: the shop (ShopParams in Part 1, and SHOP_K in Part 4), gamma (GAMMA), the scoring rule (score_policy is the only scorer) and the seeds (SEEDS, 0 to 9) for the sweep and Q-learning.

Not the same: the days. In Part 3 the sweep used 33,000 days and Q-learning used 100,000. Value iteration used none. 
In the equal-days test the sweep needs at least 2 episodes per level, which is 2,200 days, so at 1,000 and 3,000 days it used more days than Q-learning. The table shows the days it used.

## 2. Why each route behaves as it does

Order-up-to sweep. The principle: it searches inside a small family of rules (one number, S). It finds the best rule in the family, and that is the true optimum only if the optimum is in the family. I expected it to be perfect without a fee and weak with a fee, and the run confirmed this. With no fee the best policy is "order up to 4 when stock is 3 or less", the sweep picked level 4 and its regret was 0.0 (lecture shop, 33,000 days). With a fee of 200 the best policy is "order up to 6 when stock is 2 or less". No single S can say that, so the sweep's regret stayed at 983.3 tenge and did not improve with more days (983.3 at 30,000 days and at 100,000 days). It stops being right when the best policy has a different shape from the family, and it cannot be used without a simulator.

Value iteration. The principle: the Bellman backup is a contraction with factor gamma, so repeating it from any start gives the same unique answer, and the best order in each state for that answer is optimal. I expected an exact answer, no randomness and no days, and the run confirmed this: regret 0.0 by definition, no spread, 0 days, 24,882 backups at fee 200 (25,476 at fee 0, in 386 sweeps), about 0.02 seconds. With gamma 0.95 the error shrinks only by a factor 0.95 per sweep, so it needs hundreds of sweeps. It stops working when there is no table P and R (the manager does not know the demand), when the table is wrong, or when the state space is so big that one sweep over the table is impossible.

Q-learning. The principle: it is the same Bellman equation, but with one sampled day instead of the full expectation. It converges to the right answer if every state and order is tried again and again and the step sizes shrink in the right way (their sum is infinite, but the sum of their squares is finite). The step size alpha divided by (1 + n/50) shrinks like 1/n, so it fits. A constant step size would leave noise. I expected an answer close to the optimum but not exact, with differences between seeds, getting better with more days at first. The run showed this: at fee 200 the mean regret fell from 641.8 (1,000 days) to 351.4 (3,000), 204.6 (10,000) and 46.2 (30,000). But at 100,000 days it was 86.2, not better. The sd across seeds is 40.5 and 108.2, and the worst regret is 135.5 and 373.9, so these two means cannot be told apart in my experiment. With epsilon 0.2 the agent keeps exploring, and the final policy of one seed can differ at one stock level. Q-learning stops being the right tool when days are expensive, when the state space is too big for a table, when demand changes over time (a shrinking step size cannot follow it), or when the budget is too small to visit each state and order.

## 3. What was measured

Lecture shop (fee 0), ten seeds, Q-learning 100,000 days, sweep 33,000 days. The optimum is 8,460.2 tenge. Sweep: score 8,460.2, regret 0.0. Value iteration: score 8,460.2, regret 0.0. Q-learning: mean score 8,421.0, sd 41.5, min 8,341.5, max 8,460.2, mean regret 39.2.

Shop with a fee of 200 tenge per delivery, same seeds. The optimum is 6,065.5. Sweep: score 5,082.2 (it picked level 4 on every seed, sd 0.0), regret 983.3. Value iteration: regret 0.0. Q-learning with 100,000 days: mean score 5,979.3, sd 108.2, min 5,691.6, max 6,044.3, mean regret 86.2.

Equal days, fee 200, ten seeds (mean regret in tenge, with sd and max for Q-learning and max for the sweep):

1,000 days: Q-learning 641.8 (sd 355.3, max 1,424.8). Sweep used 2,200 days: 1,004.2 (max 1,192.5).
3,000 days: Q-learning 351.4 (sd 221.3, max 747.6). Sweep used 2,200 days: 1,004.2 (max 1,192.5).
10,000 days: Q-learning 204.6 (sd 203.2, max 687.3). Sweep used 9,900 days: 1,004.2 (max 1,192.5).
30,000 days: Q-learning 46.2 (sd 40.5, max 135.5). Sweep used 29,700 days: 983.3 (max 983.3).
100,000 days: Q-learning 86.2 (sd 108.2, max 373.9). Sweep used 99,000 days: 983.3 (max 983.3).

Why I chose a fee of 200. The 4a table shows how much the best order-up-to rule loses as the fee grows: 0.0 at fee 0, 54.3 at 50, 352.1 at 100, 983.3 at 200, 1,896.2 at 300 and 2,864.5 at 400. At 50 and 100 the loss is small compared with the spread of Q-learning, so a comparison there would say little. At 200 the loss is large and clear, and the fee is equal to the 200-tenge margin on one unit, which is a believable cost for a shop. At 300 and 400 a delivery would cost more than the margin, and the shop becomes a different business.

Why regret and not the score. With a fee the scores can be negative and change with the fee, so percentages mean nothing. Regret in tenge against the exact optimum means the same thing for all three routes. Why the same seeds. The demand and the exploration are then the same for every route, so a difference between rows is not just luck. To reproduce: run the notebook top to bottom with FIXED_COST = 200. The seeds fix every number.

## 4. The choice, and what would reverse it

My recommendation is value iteration, for a manager who knows the demand distribution and so can write the transition table. It is exact (regret 0.0 at fee 0 and at fee 200), it needs no days (a real day costs a day, and 100,000 days is about 274 years), and it runs in a fraction of a second. Against the sweep it wins by 983.3 tenge at fee 200, which is about 16 percent of the optimum of 6,065.5, and that gap does not close with more days. Against Q-learning it wins by 86.2 tenge on average at 100,000 days (46.2 at 30,000 days), with a spread of 108.2 tenge, and it uses no days.

For a manager who has only the days that have passed and no table, Q-learning is the only route of the three that can run on the real shop, because the sweep needs a simulator and a simulator is a model. The price is days: at fee 200 it needed about 30,000 days to get its mean regret under 50, which is over 80 years of real trading. So in practice that manager should first estimate the demand from the first weeks of sales, and then run value iteration on the estimate.

What would change my recommendation:
If there is no model and no simulator and only a few thousand days, Q-learning is the choice. At 1,000 to 3,000 days its mean regret (641.8 and 351.4)                                                             is below the sweep's 1,004.2, though at 1,000 days its sd (355.3) is large.
If the fee is 0 and there is no table, the sweep is as good as the optimum (regret 0.0) and is the simplest to run and explain.
If the number of states were large, neither value iteration nor a Q-table would fit in memory.
If demand changes over time, I would pick a method that keeps learning.

## 5. What this comparison cannot settle

I used one shop (capacity 10 and one demand distribution), two fees in full (0 and 200; the 4a table covers six fees but only for the sweep against the optimum), ten seeds, and one setting of the learner (alpha 0.5, half-life 50, epsilon 0.2, none varied).

Differences smaller than the spread between seeds are not findings. Q-learning's 86.2 at 100,000 days against 46.2 at 30,000 days is such a case (sd 108.2 and 40.5), so I do not claim that more days made it worse. Ten seeds also give only a rough estimate of the sd. The order of the routes at fee 200 is clear: the sweep's regret is 983.3, Q-learning's is 86.2 and value iteration's is 0.0, and these gaps are far larger than the spread. But the sweep's sd of 0.0 only says it picked the same level every time. It does not say the sweep is accurate.

To make this more reliable I would run 30 to 50 seeds, vary alpha, half-life and epsilon, try more fees and other demand distributions, and test a shop whose demand changes. This weakens section 4 in one important way: value iteration wins only if the table is true, and a real shop cannot promise that.

## 6. AI-use declaration
I used Claude to write the code and partially to understand the results.
