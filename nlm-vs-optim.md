# nlm vs optim for likelihood maximization

I have always used 'nlm' to maximize the likelihood (or to be exact, to minimize the negative log(likelihood) function). I have occasionally used 'optimize' for 1-dimensional cases, but never felt the need to investigate 'optim'.

I've just been putting together a function for two-species occupancy estimation (occ2sps), and come across simulated data sets that look perfectly normal but estimation (with 'nlm') gives occupancy = 1 and probability of detection = 0. (The same problem arises in PRESENCE, and can be worked-around by providing suitable starting values.) The problem may be that once the values on the logit scale become very big or very small, the likelihood is effectively flat. So I wanted to try constraining the coefficients on the logit scale to (-10, 10) which corresponds to probabilities in (0.00004, 0.99995). That meant switching to 'optim' with method L-BFGS-B, which worked fine.

Some of the other functions in 'wiqid' where estimation fails with parameters at boundaries may work better with constraints implemented with 'optim'.