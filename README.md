# SBTimeSeries

What is done so far:

    (i) SBTS (algorithm in the paper) is fully implemented and more efficient than the paper, runtime for 100 paths is 10x faster.

General recommendations for the following:

    1. Any data generation you do, compute the distance (using nearest_distance) and ESS (diagnostics=True) for the SBTS. This will tell you if the SBTS is actually generating new data according to the true model or just copying the samples. For the distance, always compute it for two series coming from the true model first, so you have an idea of where the range of distance should fall, and then compute SBTS-sample distance. Using this information you can then try to adjust the bandwidth (still researching on what the best selection method for this is)

    2. If your true model is Markov, use last_weights=True since it will save a lot of computation time when you run the SBTS.

    