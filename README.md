# rKTs data

The data of [rKTs](https://www.rkts.org): catalogs, collections, etexts, alignments and notes. The site's code lives
in [rktsistb/rkts_code](https://github.com/rktsistb/rkts_code).

The server serves this repository read-only under `/data/` and fetches `main` every 15 minutes: a commit pushed here
is live within that time, without a redeploy. Only fast-forwards are applied; rewritten history (force push) stops
the updates until someone fixes the server's checkout.

History: the `data/` folder of [brunogml/rkts1](https://github.com/brunogml/rkts1), moved to the repository root.
