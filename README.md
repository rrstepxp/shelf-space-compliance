# Shelf-Space Compliance Across a Store Network

**Turn a routine store data extract into a ranked list of stores that are off plan, so a compliance team audits the right stores instead of walking every aisle.**

Built in R. Takes 1,200 rows of monthly store data and returns a short, ranked exception list a non-analyst can act on in seconds.

---

## The problem

A supplier pays a retailer for shelf space through a merchandising agreement, so how much space a store gives a product is a contracted, paid-for asset, not a cosmetic choice. When a store drifts from the agreed layout, money moves the wrong way. A store that under-allocates shortchanges a supplier who already paid for the space. A store that over-allocates to one seasonal line starves higher-value categories the retailer earns more from. Strong planogram compliance has been tied to a profit lift of roughly 8 percent, mostly through fewer stockouts and less overstock (SafetyCulture, 2026).

The catch is that nobody knows which stores are off plan without physically checking them. This project fixes that by scoring every store and surfacing only the ones worth a look.

## What it does

The logic is deliberately simple so the output can be trusted and handed off:

1. **Roll up to one row per store.** The raw file repeats each store across months, but shelf space is a fixed store attribute, so it collapses to 113 distinct stores.
2. **Measure each store's shelf-share.** The compliance metric is the product's shelf space as a percent of the store's total shelf space.
3. **Set a fair baseline inside each store format.** A convenience store and a large destination store should not be judged against the same target, so the baseline is the average shelf-share within each format (Convenience, Chemist, Destination), with the standard deviation describing the normal spread.
4. **Flag the outliers.** Each store gets a z-score, how many standard deviations it sits from its own format's average. Beyond 1.5 is a `Review` case, beyond 2 is a `Priority` case. This keeps the flag fair across formats of very different sizes.
5. **Rank and route.** The exceptions come out ordered worst-first, each row carrying its format, shelf-share, and deviation, so a category manager can work the list top down without touching the code.

## Result on the current data

Out of 113 stores, only 16 fall outside their format norm and just 2 are priority cases. Both priority stores are Destination stores giving this single product roughly two-thirds more shelf-share than a typical store in their format. Those are the two stores worth a physical audit first, whether the cause turns out to be an error, a local decision, or a real breach of the agreement.

That is a compliance team's starting worklist, produced from a file the retailer already has.

## Why this maps to trust, safety, and integrity work

The shape of this problem is the same one that shows up in fraud, abuse, and platform integrity:

- A large population where almost everything is fine and a small fraction is not.
- A fair, peer-relative baseline instead of one blunt threshold, so you do not punish a store (or a user, or an account) for being a different size than the rest.
- A statistical signal that separates real outliers from noise.
- An output built as a **ranked queue for human review**, not an automatic verdict.

Swap "store" for "account" and "shelf-share" for any behavioral metric and this is an abuse-detection triage pipeline. The framing here is governance and revenue assurance; the method transfers directly to integrity and safety.

## Run it

1. Clone the repo.
2. Put `store_data_mod11.csv` in the project folder (included here).
3. Open the notebook in Jupyter with an R kernel, or run the R code in RStudio.
4. Run top to bottom. It prints the per-format baseline, the tier counts, the ranked exception list, and two charts.

No new systems or licenses are needed. The whole method runs on the store extract, R, and a reviewer to act on the flagged list.

## Contents

| File | What it is |
|------|-----------|
| `compliance_proposal.ipynb` | The analysis: aggregation, baselining, z-score flagging, and the exception list, with a written walk-through of each step |
| `store_data_mod11.csv` | The store data extract (1,200 monthly rows across 113 stores) |

## Skills shown

R, exception and anomaly detection, z-score / statistical baselining, data aggregation and cleaning, data visualization, and translating an analysis into an operational worklist a non-technical team can act on.

## References

Gruen, T. W., Corsten, D., & Bharadwaj, S. (2002). *Retail out-of-stocks: A worldwide examination of extent, causes, and consumer responses.* Grocery Manufacturers of America. https://www.supplychain247.com/images/pdfs/GMA_2002_Worldwide_OOS_Study.pdf

NIST/SEMATECH. (2012). *What are outliers in the data?* In *NIST/SEMATECH e-Handbook of Statistical Methods* (Section 7.1.6). https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm

SafetyCulture. (2026). *Planogram compliance: The ultimate guide.* https://safetyculture.com/topics/planogram/planogram-compliance
