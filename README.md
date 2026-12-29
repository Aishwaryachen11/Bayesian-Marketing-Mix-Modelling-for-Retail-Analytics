# Which ads are pulling their weight?

Shops often advertise more when they're already busy. So did the ads bring people in, or were they coming anyway?

With real data you can never be sure of the answer. So I invented a store, chose the true effect of its ads, hid it from a Bayesian model, and checked whether the model could find it.

[**Open the notebook**](Bayesian%20Marketing%20Mix%20Modelling.ipynb)

## It could, but only if it knew about the seasons

| Effect of digital ads | |
|---|---|
| The truth | 0.050 |
| Model that knows about seasons and promotions | 0.053 |
| Model that ignores them | 0.096 |

![Two estimates: one sits on the truth, the other is almost double](ignoring-seasons.png)

The careless model gives digital ads nearly twice the credit they deserve. It's also very confident about it, which is the scary part.

## What if we moved the money?

| Change | Model's guess | 95% range | Truth |
|---|---|---|---|
| Digital +20% | +11.8% visits | +8.8% to +14.8% | +11.1% |
| TV -50% | -18.3% | -22.2% to -14.3% | -18.3% |
| Both | -8.7% | -13.7% to -3.3% | -9.3% |

## How it works

- **The store:** 180 days of made-up visits, driven by digital ads, TV ads, seasons and promotions.
- **The model:** Bayesian Poisson regression in PyMC. Instead of one answer, it gives a range of likely ones.
- **The checks:** all five true effects fall inside the model's 95% ranges, and 95% of days fall inside its predictions.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

## What to keep in mind

**The data is simulated.** That's the point, but it also makes life easy: the model has exactly the right shape for the store. Real marketing is messier. Ads have delayed effects, returns shrink as you spend more, and nobody hands you the list of things to control for.
