# Apex Token Launch Radar

An offline dashboard entry for Make.fun's Token Launch Radar bounty. The Node.js entry reads the sealed DefiLlama snapshot, ranks pre-token protocols by a transparent implied-value model, separates live-token protocols, and generates dashboard data, screenshots, and the required dossier.

The model combines TVL, seven-day growth, and protocol maturity. It does not special-case protocol names. Farm plans are generated from category, chain, TVL, and age data.
