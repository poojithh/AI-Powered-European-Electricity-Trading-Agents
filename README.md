# TradingAgents Energy | European Intraday Power Markets

**Guguloth Sai Poojith** · B.Tech Mechanical Engineering · IIT Madras · Class of 2027

[LinkedIn](https://www.linkedin.com/in/sai-poojith-58901a29a/) · [Email](mailto:me23b106@smail.iitm.ac.in) · [GitHub](https://github.com/poojithh) · [Energy framework](https://github.com/JackPieCZ/TradingAgents-Energy)

[Market brief](#market-brief) · [AI workflow](#ai-workflow) · [Data coverage](#data-coverage) · [Validation plan](#validation-plan) · [Quick start](#quick-start)

**When a wind forecast changes after the day-ahead auction, how much of that change has the intraday market already priced in?**

My work in flight dynamics and machining research taught me to check how a change in one input affects a physical system. European power markets add a second question that interests me as an aspiring market analyst. Even if a forecast revision changes the amount of electricity the grid needs, does it change what a trader should expect at the current price?

This portfolio case study explores that question through the open-source TradingAgents Energy framework. The framework supplies the agents and market data tools. My focus here is the worked market brief and how I would test the agents’ conclusions.

## Market brief

> **Illustrative scenario** · Czech electricity market · 18:00–19:00 local delivery · All figures are hypothetical.

| Input | Earlier estimate | Latest estimate | Change |
|---|---:|---:|---:|
| Demand | 8,000 MW | 8,100 MW | +100 MW |
| Wind generation | 600 MW | 350 MW | −250 MW |
| Solar generation | 200 MW | 200 MW | 0 MW |
| **Residual load** | **7,200 MW** | **7,550 MW** | **+350 MW** |

Residual load equals demand minus wind and solar generation. Over this one-hour delivery period, the revised forecasts imply that other sources must supply an additional **350 MWh**.

**What I would tell the desk**

> The evening balance looks tighter. Lower wind accounts for 250 MW of the 350 MW revision. Intraday trades now average €91/MWh against an €84/MWh day-ahead price. Before interpreting the €7/MWh premium, I’d check when those trades occurred. If most came before the wind update, the average tells us little about the market’s response. Additional imports or a returning generator could also offset the shortfall.

**What would change my view?** I would look for a reversal in the next wind forecast, higher scheduled imports or a confirmed return to service. I would also check executable quotes because a volume-weighted average price can lag a fast-moving market.

## AI workflow

Four specialised analysts share summaries through the framework’s `analyst_context` field. Each answers a different question about the same delivery period.

| Analyst | Evidence | Question for the desk |
|---|---|---|
| Weather and forecasts | Wind, solar and demand forecast revisions | How much did the expected balance change since the auction? |
| System conditions | Generation, load, cross-border flows and outages | Can available supply cover the change? |
| News and regulation | Outage notices, public REMIT messages and demand surprises | Which event is new, when was it published and which hours does it affect? |
| Prices and trading | Day-ahead prices, intraday trades and adjacent delivery periods | Did prices move before or after the update? |

<details>
<summary><strong>View the original framework architecture</strong></summary>

![TradingAgents Energy architecture](https://raw.githubusercontent.com/JackPieCZ/TradingAgents-Energy/main/assets/schema.png)

</details>

### Proposed reporting automation

I would save one structured record per delivery period so an analyst can trace a summary back to its inputs. The example below uses the same hypothetical figures as the market brief. A missing timestamp is a reason to flag the record for review.

```json
{
  "market": "CZ",
  "delivery_hour_local": "18:00–19:00",
  "residual_load_revision_mw": 350,
  "day_ahead_eur_mwh": 84,
  "intraday_vwap_eur_mwh": 91,
  "spread_eur_mwh": 7,
  "forecast_published_at": null,
  "review_required": true,
  "reason": "Confirm the forecast publication time before attributing the price move."
}
```

For a daily report, I would sort records by the size of the forecast revision, attach source links and separate verified events from those awaiting review. Python would calculate the spreads and energy balances. The language model would summarise the evidence and highlight conflicting signals.

## Data coverage

| Market | Sources documented by the framework | Available analysis |
|---|---|---|
| Czech Republic (CZ) | [OTE](https://www.ote-cr.cz/en), [ENTSO-E](https://transparency.entsoe.eu/), [Open-Meteo](https://open-meteo.com/) | Day-ahead prices, continuous intraday VWAP, three intraday auctions and imbalance settlement |
| Germany–Luxembourg (DE-LU) | [SMARD](https://www.smard.de/), ENTSO-E, Open-Meteo | Day-ahead prices, generation mix, load, residual load and cross-border flows |

I would start the intraday evaluation in CZ because the documented feeds include intraday transactions. For DE-LU, I would first assess the relationship between residual load and day-ahead prices. Testing the same intraday hypothesis there would require comparable trade data.

## Validation plan

| Test | What I would measure |
|---|---|
| Forecast value | Compare the agents’ directional calls with a simple residual-load rule on the same unseen delivery periods. Report accuracy and the share of periods with a call. |
| Timing | Use only forecast versions, notices and trades available at the decision timestamp. Keep later revisions out of historical inputs. |
| Commercial value | Compare simulated outcomes against a no-trade baseline after spreads, fees and slippage. Report drawdown and sensitivity to execution delays. |
| News quality | Manually review a sample of alerts for the correct market, event time and affected delivery hours. Count duplicates and unsupported claims. |
| Added value of each agent | Repeat the evaluation with one analyst removed at a time and compare accuracy, response time and API cost. |

These are proposed tests. This case study makes no claim about realised returns or independently verified model performance.

## Quick start

The following commands run the upstream project in **Windows PowerShell** with Conda installed. You will need an [ENTSO-E account and API token](https://transparency.entsoe.eu/) and an API key for your chosen language model. Provider charges may apply.

```powershell
git clone https://github.com/JackPieCZ/TradingAgents-Energy.git
Set-Location TradingAgents-Energy
conda create -n tradingagents python=3.13 -y
conda activate tradingagents
python -m pip install -r requirements.txt
python -m pip install entsoe-py openmeteo-requests requests-cache retry-requests
Copy-Item .env.example .env
notepad .env
```

Set `ENTSOE_API_KEY` and the key for your configured provider, such as `GOOGLE_API_KEY` or `OPENAI_API_KEY`. Keep the populated `.env` file out of version control.

```powershell
python tests/smoketestA.py
python -m cli.main
```

<details>
<summary><strong>Python example for a historical Czech delivery date</strong></summary>

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG
from dotenv import load_dotenv

load_dotenv()

config = DEFAULT_CONFIG.copy()
config["market_area"] = "CZ"  # or "DE-LU"

ta = TradingAgentsGraph(debug=True, config=config)

# Analyze CZ market for May 4, 2026 delivery
_, decision = ta.propagate(
    delivery_period="2026-05-04",
    trade_timestamp="2026-05-04T14:00",
    market_area="CZ",
)
print(decision)
```

A historical timestamp alone does not establish that every data source returns the exact forecast version available at that time. Check the source timestamps before using the output in a backtest.

</details>

## Sources and credits

- [TradingAgents Energy](https://github.com/JackPieCZ/TradingAgents-Energy) provides the European power market adaptation, data connectors and architecture diagram. See its [change log](https://github.com/JackPieCZ/TradingAgents-Energy/blob/main/CHANGELOG.md).
- [TauricResearch TradingAgents](https://github.com/TauricResearch/TradingAgents) provides the original multi-agent framework. The [research paper](https://arxiv.org/abs/2412.20138v7) explains its design.

- **Sai Poojith** · Portfolio case study, illustrative market brief and proposed evaluation approach.