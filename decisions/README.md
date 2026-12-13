# Why we made these decisions

Use this folder to record the reasoning behind architecture choices, so we remember why we did something when we come back to it later.

For each decision, note the date, what problem we were trying to solve, the options we considered, what we chose, the trade-offs and whether the decision still stands.

So far we've agreed to keep the frontend and backend separate, split infrastructure from delivery, include Helm from the start, use one low-cost K3s node and avoid a load balancer. Harness is our first choice if it proves suitable, and Vidya is where we'll document everything.

We can revisit any of these choices as we learn.
