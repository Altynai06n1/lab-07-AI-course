# DECOMPOSITION: the task in named parts, before any code

## 1. The subproblems

P1. Shop and scoring. This part defines the shop (demand, prices, delivery fee, capacity). It can simulate one day, give the tables P and R, and score any policy exactly. 

P2. Order-up-to sweep. It tries every rule "top the shelf up to S" in the simulator and keeps the S that did best. It needs only a simulator.

P3. Value iteration. It repeats the Bellman backup over the whole table until the values stop changing, then takes the best order in each state. I write the backup. It needs P and R.

P4. Q-learning. It lives in the shop day by day, picks orders with epsilon-greedy, and updates one entry of Q after each day. I write the choice and the update. It never sees P or R.

P5. Checks. check_bellman_backup and check_q_learning test my functions on small cases with known answers. They run before I trust any result from P3 and P4.

P6. Comparison. It runs the three routes on the same shop, same gamma and same ten seeds, scores every policy with P1, and reports regret, the spread over seeds, and the cost in days, backups and seconds.

P7. Change one condition. It shows how far the best order-up-to rule is from the optimum for several fees, picks one fee K above 0, repeats the comparison there, and then gives Q-learning and the sweep the same number of days.

Is the set complete and without repeats? A reader can check it against the README. Every part of the README has one subproblem: Part 1 is P1, Part 2a is P3, Part 2b is P4, Part 3 is P6, Part 4 is P7, Part 5 (results.json) is the output of P6 and P7, and the written justification is P8. Every file I hand in has one producer. Nothing repeats because of one rule: only P1 scores a policy. The routes only return policies, and P6 only compares scores it got from P1. So no route can use its own scoring.

Is a smaller set possible? P2, P3 and P4 could be one part called "the three routes". I keep them apart because each is allowed to know something different (a simulator, a table, only days), and that difference is the whole point of the comparison. P5 could be inside P3 and P4, but I keep it separate because it tests the function itself on known answers, not the results of a run. P6 and P7 could be joined, but P7 changes the shop and the budget while P6 does not, so keeping them apart shows what the change did.

## 2. Inputs, outputs and data flow

P1 takes the shop settings (capacity, price, unit cost, holding cost, shortage cost, demand probabilities, delivery fee K), gamma and a policy. It gives P (shape actions x states x states), R (states x actions), the mask (states x actions, true or false), one simulated day (next stock and reward), and one score in tenge.

P2 takes the simulator, gamma, the number of episodes per level and a seed. It gives a policy (a list of nS orders), the level S it picked, and the days it used.

P3 takes P, R, the mask and gamma. The backup function takes a value vector V of shape (states) and gives Q of shape (states x actions). 
The driver repeats this and gives the final values, the policy, the number of sweeps and the number of backups.

P4 takes the simulator as a source of days, gamma, the number of days, a seed, and the settings alpha, half-life and epsilon. Each day epsilon_greedy gets Q, the state, the mask and a random generator, and gives one order that fits. q_update gets Q, state, action, reward, next state, alpha, gamma and the mask, and changes one entry of Q in place. At the end it gives a policy.

P5 takes my three functions and either passes or raises an error that names the failed case.

P6 takes the shop, gamma, the seeds 0 to 9 and the day budget. It gives one table: score mean, sd, min and max, mean regret, days, backups and seconds for each route, plus the optimum.

P7 takes a list of fees, the chosen fee K and a list of day budgets. It gives the fee table, the comparison table at K, and the table of regret against days.

P8 takes all those tables and results.json, and gives JUSTIFICATION.md.

Data flow, in order:
1. P1 builds the shop and from it P, R and the mask.
2. P5 tests my three functions. Only after they pass do I use P3 and P4.
3. P3 reads P, R and the mask and gives the optimal policy. Its score from P1 is the optimum.
4. P2 (uses the simulator) and P4 (uses days) each give a policy.
5. P1 scores all three policies. P6 turns the scores into regret and spread.
6. P7 repeats steps 1 to 5 with a fee above 0 and with equal day budgets, and the last cell writes results.json.
7. P8 reads the numbers and writes the recommendation.

Could someone build one part from this text alone? For the functions I write, yes. bellman_backup returns reward + gamma times (P times V), turned into shape states x actions. epsilon_greedy returns a random order that fits with probability epsilon, otherwise the fitting order with the biggest Q. q_update moves Q[state, action] toward reward + gamma times the biggest Q of the next state over orders that fit, and it does not set the future to zero on the last day of an episode.

When something goes wrong:
If value iteration does not converge, I report the last change in V and do not treat the result as the optimum for regret.
If a route gives an order that does not fit, that is a bug. epsilon_greedy only chooses among orders that fit, and check_q_learning tests this.
If Q-learning never tried some state and order, that entry of Q stays at its start value and the policy there is a guess. The regret shows it, and I read it as "too few days", not as something to hide.
If P has wrong shape or the rows do not sum to 1, check_bellman_backup finds it. One of its cases is computed by hand from the shop's own rules.
If K is not above 0, or a budget row is missing, the last notebook cell lists it as missing.

## 3. Constraints, assumptions and the reason for the split

Constraints.
All routes: same shop, same gamma (0.95), same scoring rule (exact, endless shop, start stock 5), and the same ten seeds for the routes that use randomness. Only the route may differ.
P3 may use P and R and uses no days.
P4 may not read P or R. It updates one entry from one sampled day. The step size comes from the driver and gets smaller as a pair is visited more. The last day of a 100-day episode must still look ahead.
P2 may only simulate. In the equal-days test it needs at least 2 episodes per level, which is 2,200 days, so for the smallest budgets it uses more days than Q-learning. I must say this.
P8: every number must be one my notebook printed, with the shop (fee), the seeds and the days.

Assumptions, and where each one matters.
1. Demand is the same every day and independent between days, so stock is a good state. This matters for P3 (the table is right) and P4 (one day is a fair sample).
2. The table P and R is the same shop that the simulator samples from. This matters for the comparison in P6, so that all three routes solve the same problem.
3. Gamma 0.95 in an endless shop is a fair model of a shop that runs for years. This matters for the scoring in P1 and P6.
4. Ten seeds show roughly how far one run of a random route can be trusted. This matters for P6 and P8.
5. The Q-learning settings (alpha 0.5, half-life 50, epsilon 0.2) are reasonable, and I did not tune them. This matters for how far I can trust the Q-learning numbers.
6. In a real shop a day costs a day (100,000 days is about 274 years). This matters for P7 and P8.

Why this split. I split by what each route is allowed to know (simulator, table, or only days), and I made scoring and comparison their own parts.

One split I considered and rejected: one part per route, where each route also evaluates itself. It is shorter, but then each route would score itself in its own way: the sweep by its noisy simulated returns, value iteration by its own V, Q-learning by its own learned Q. Those numbers cannot be compared, and Q-learning's own Q is biased by its training. Keeping one exact scorer in P1 makes regret mean the same thing for all three routes. I also rejected splitting by the five notebook parts, because that follows the layout of the notebook and not the questions in the task.

The assumption that would hurt most if wrong: that the shop I plan and learn on is the real shop, with the same demand every day (assumptions 1 and 2). All the scores come from the simulated shop with known demand. If real demand changes (a season, a new competitor), the policy is best for a shop that no longer exists. Value iteration would suffer most, because it trusts the table completely. Q-learning with a step size that never shrinks could follow a change, but the shrinking step size used here would not.
