# True_Efficient_Frontier
Simulating how estimation error distorts mean-variance efficient frontiers, based on Broadie (1993).
# Estimation Error and the Efficient Frontier

If you've ever built a mean-variance portfolio from historical data, you've probably wondered: how much can I trust this? This small project tries to answer that with a simulation.

It's a Python reproduction of the experiment in Mark Broadie's paper *"Computing efficient frontiers using estimated parameters"* (1993). The idea is simple. We pretend we know the true parameters of five securities, generate 24 months of fake returns from them, estimate the parameters from that sample (like a real investor would), and then compare three frontiers:

 **True frontier**: built from the true parameters. Nobody gets to see this in real life.
 **Estimated frontier**: built from the sample estimates. This is the only one you can actually observe.
 **Actual frontier**: take the portfolio weights from the estimated frontier, then evaluate them with the *true* parameters. This shows what you really get if you invest based on your estimates.

## What you'll see

The estimated frontier looks great, and the actual frontier is much worse. The optimizer loves assets whose returns happened to be overestimated, so it piles into them. This is the "error maximization" effect Broadie describes. Minimum-variance portfolios hold up much better than maximum-return ones, because variances are easier to estimate than mean returns.

## Getting started

```bash
pip install numpy scipy matplotlib
python frontiers.py
```

The script prints the true and estimated means, saves the plot as `frontiers.png`, and shows it on screen.

## How it works

1. Set the true monthly means, standard deviations and correlations (Table 1 in the paper).
2. Simulate 24 months of returns from a multivariate normal.
3. Estimate means and the covariance matrix from the sample.
4. Compute long-only frontiers with `scipy.optimize` (SLSQP) for the true and estimated parameters.
5. Evaluate the estimated-frontier weights under the true parameters to get the actual frontier.
6. Plot all three.

## Things to try

- Change `T` to 60 or 120 and watch the actual frontier move toward the true one.
- Change the seed (`default_rng(1)`) to see how different samples change the picture.
- Loop over many runs and average the results, as the paper suggests.

## Notes

- Short-selling is not allowed (weights between 0 and 1). The paper's appendix isn't included in the excerpt I used, so this is my assumption, though it matches the paper's figure where the max-return portfolio is 100% in one security.
- Results won't match the paper's figure exactly, because the random sample is different.

## Reference

Broadie, M. (1993). Computing efficient frontiers using estimated parameters. *Annals of Operations Research*, 45, 21-58.
