# MarketLens â€” DSAN 6000 Final Report

Jianan Huang Â· Georgetown University Â· Industry Track

[Read the Quarto manuscript](https://jianan-huang.github.io/dsan6000-marketlens/) Â· [Download PDF](https://jianan-huang.github.io/dsan6000-marketlens/index.pdf) Â· [Source and evidence package](https://jianan-huang.github.io/dsan6000-marketlens/downloads/marketlens-reproduction.zip)

The report screens 14 eligible Amazon Electronics branches and explores 3,000 sampled low-rating reviews across all 17 clusters. It includes the data lineage, three-worker Spark execution evidence, independent numeric verification, model diagnostics, limitations, and proposed product research.

## Contents and reproduction

The manuscript website provides its PDF under **Other Formats**. Its reproduction package contains pipeline code, editable Quarto manuscript, figures, aggregate tables, compact assignments, execution evidence and reproduction instructions. Raw archives, reviewer IDs, credentials and SSH keys are excluded.

The files under `publish/` are ordered base64 chunks of the reviewed static website archive. The Pages workflow verifies its SHA-256 fingerprint, restores the archive and deploys it. This preserves the reviewed PDF and figures exactly. To inspect the website locally, concatenate and decode the chunks, then extract the ZIP. For analysis and report source, download the reproduction package linked above.

Original data: [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/). Interpretations remain exploratory; the report does not claim independent human validation or establish commercial demand.
