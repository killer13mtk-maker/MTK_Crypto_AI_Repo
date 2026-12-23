# MTK Crypto AI

Free-first research prototype for crypto market-data collection and later paper-trading research.

## Run Phase 1 in Google Colab

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/killer13mtk-maker/MTK_Crypto_AI_Repo/blob/main/notebooks/01_phase1_market_data.ipynb)

1. Open the Colab notebook using the badge above.
2. In Colab, choose **Runtime → Run all**.
3. Approve Google Drive mounting when prompted.
4. CSV data and the quality report will be saved under `MyDrive/MTK_Crypto_AI/`.

## Phase 2: Baseline research model

After Phase 1 has saved the CSV files to Google Drive, open [the Phase 2 notebook](https://colab.research.google.com/github/killer13mtk-maker/MTK_Crypto_AI_Repo/blob/main/notebooks/02_phase2_baseline_model.ipynb) and choose **Runtime → Run all**. It trains a simple chronological-holdout baseline and saves test metrics and paper-signal candidates under `MyDrive/MTK_Crypto_AI/reports/phase2/`. These are research outputs only, not live trading signals.

## Current scope

- Public Binance Vision Spot klines only (BTCUSDT, ETHUSDT, SOLUSDT; 15m, 1h, 4h; 180 days).
- Data validation report.
- The baseline notebook is committed; no successful Colab training run or model metrics have been verified yet.
- No Futures feed, exchange account keys, or live order execution is included.

## Safety

This repository is for research and paper-trading development. Historical performance does not guarantee future results. Do not add exchange secrets to notebooks or commit them to GitHub.
