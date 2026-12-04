# Project Rules for Codex (A-Share Quant Web)

## 1. Architecture Map (Do NOT run full-repo search unless asked)
- `backend/app/api/`: FastAPI routes (thin controllers only)
- `backend/app/schemas/`: Pydantic request/response contracts
- `backend/core/data/`: A-share data fetcher & cleaning (`data_fetcher.py`)
- `backend/core/backtest/`:
  - `engine.py`: Event loop (`AShareBacktester`)
  - `rules.py`: T+1, 10%/20%/30% price limits, fees, slippage
  - `metrics.py`: Alpha, Sharpe, max drawdown
- `backend/strategies/`: One file per strategy, inheriting `BaseStrategy`
- `backend/bridge/`: APScheduler & miniQMT signal bridge
- `frontend/src/types/`: TS interfaces mirroring `backend/app/schemas/`
- `frontend/src/components/charts/`: ECharts Equity & K-line components
- `config/trading.yaml`: Fees, risk limits, default params

## 2. Token-Saving & Edit Discipline
- **Minimal Diff**: Only modify files explicitly mentioned by the user. Never refactor, reformat, or touch unrelated code/imports.
- **No Broad Exploration**: Do not scan `data/`, `logs/`, `node_modules/`, or unrelated folders. Ask first if a needed file path is missing.
- **File Size Cap**: Keep new or edited files under 250 lines; extract helpers instead of bloating existing files.
- **Concise Verification**: Run only targeted tests (e.g., `pytest tests/test_rules.py -q --tb=short`).
- **Brief Output**: Summarize changes in <= 5 bullet points (file path + what changed). No lengthy explanations.
