# Trading Tools

A collection of trading utilities, indicators, alerts, strategies, and automation experiments built for **MetaTrader 4**, **MetaTrader 5**, and **TradingView**.

The repository is intended to keep multiple trading-related projects in one organized codebase while maintaining clear separation between platforms, indicators, Expert Advisors, strategies, scripts, and reusable components.

---

## Platforms

| Platform         | Language    | Primary Use                                     |
| ---------------- | ----------- | ----------------------------------------------- |
| **MetaTrader 4** | MQL4        | Indicators, Expert Advisors, alerts, scripts    |
| **MetaTrader 5** | MQL5        | Indicators, Expert Advisors, alerts, utilities  |
| **TradingView**  | Pine Script | Indicators, strategies, visual analysis, alerts |

---

## Projects

| Project                              | Platform                  | Description                                                                                                                                      |
| ------------------------------------ | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Sweep Zone + Heiken Ashi Alert**   | MQL4                      | Detects buy-side / sell-side sweep zones and combines them with Heiken Ashi color changes to generate alert conditions.                          |
| **Ichimoku Signal Tools**            | MQL4 / MQL5 / TradingView | Signal logic based on Ichimoku structure, Kumo position, Chikou confirmation, Tenkan/Kijun relationships, cloud thickness, and momentum filters. |
| **TradingView Indicators**           | Pine Script               | Custom indicators for market structure, levels, ranges, trend analysis, visual signals, and TradingView alerts.                                  |
| **Market Alert Utilities**           | MQL4 / MQL5               | Reusable alert and market-monitoring components for MetaTrader projects.                                                                         |
| **Trading Strategies & Experiments** | MQL4 / MQL5 / Pine Script | Research implementations used to test trading conditions, filters, signal combinations, and execution logic.                                     |

---

## Tech Stack

`MQL4` · `MQL5` · `Pine Script`

`MetaTrader 4` · `MetaTrader 5` · `TradingView`

---

## Repository Structure

```text
trading-tools/
├── README.md
├── LICENSE
│
├── mql4/
│   ├── indicators/
│   ├── experts/
│   ├── scripts/
│   └── includes/
│
├── mql5/
│   ├── indicators/
│   ├── experts/
│   ├── scripts/
│   └── includes/
│
├── tradingview/
│   ├── indicators/
│   ├── strategies/
│   └── libraries/
│
├── docs/
│   ├── strategies/
│   ├── screenshots/
│   └── notes/
│
└── examples/
```

---

## MQL4

The `mql4` directory contains projects developed for MetaTrader 4.

### Structure

```text
mql4/
├── indicators/
├── experts/
├── scripts/
└── includes/
```

### Indicators

Custom indicators for:

* market structure
* sweep-zone detection
* Heiken Ashi confirmation
* Ichimoku analysis
* price levels
* signal generation
* alert conditions
* visual market analysis

### Expert Advisors

Automated or semi-automated trading systems can be stored under:

```text
mql4/experts/
```

Each EA should ideally include documentation covering:

* entry conditions
* exit conditions
* filters
* risk assumptions
* supported symbols
* recommended timeframes
* known limitations

### Scripts

One-time or utility scripts belong under:

```text
mql4/scripts/
```

Examples may include:

* chart utilities
* data helpers
* object management
* testing tools
* trade-management utilities

### Includes

Reusable MQL4 components belong under:

```text
mql4/includes/
```

The goal is to avoid duplicating common logic such as:

* alert handling
* market calculations
* indicator utilities
* common signal functions

---

## MQL5

The `mql5` directory follows the same general organization.

```text
mql5/
├── indicators/
├── experts/
├── scripts/
└── includes/
```

MQL5 projects may include:

* custom indicators
* Expert Advisors
* market-analysis tools
* signal engines
* reusable trading components
* MetaTrader 5-specific experiments

Where the same idea exists in both MQL4 and MQL5, the implementations should remain platform-specific rather than forcing both platforms into a single source structure.

---

## TradingView

TradingView projects are written in **Pine Script**.

```text
tradingview/
├── indicators/
├── strategies/
└── libraries/
```

### Indicators

Visual market-analysis tools such as:

* Ichimoku-based signals
* highest / lowest range tools
* custom market levels
* trend visualization
* price-zone detection
* sweep visualization
* momentum filters
* alert conditions

### Strategies

TradingView strategy implementations belong under:

```text
tradingview/strategies/
```

Strategies should be clearly separated from indicators because they may contain:

* backtesting logic
* entry/exit simulation
* position conditions
* performance calculations
* configurable strategy parameters

### Libraries

Reusable Pine Script functions can be stored under:

```text
tradingview/libraries/
```

---

## Sweep Zone + Heiken Ashi

One of the projects in this repository combines market sweep zones with Heiken Ashi confirmation.

The general concept is:

```text
Buy-side / Sell-side Sweep Zone
            ↓
Heiken Ashi State Change
            ↓
Signal Validation
            ↓
Alert
```

The goal is to avoid treating either condition independently and instead detect cases where both structures occur together.

The implementation may evolve as sweep-zone logic, filtering, and confirmation rules are refined.

---

## Ichimoku Signal Tools

The repository also contains research and implementation work around Ichimoku-based trading logic.

Example conditions may include relationships between:

* price and Senkou Span A
* price and Senkou Span B
* Chikou Span and cloud structure
* Tenkan-sen and Kijun-sen
* Senkou Span A and Senkou Span B
* Kumo thickness
* Chikou momentum
* trend confirmation

These components can be used independently or combined into a larger signal engine.

The objective is to keep the signal conditions explicit and testable instead of hiding them inside a single opaque rule.

---

## Alerts

Alerts are an important part of the repository.

Depending on the platform, alerts may include:

* popup alerts
* sound alerts
* terminal notifications
* TradingView alerts
* signal state changes
* new-bar confirmation
* one-alert-per-condition controls

Reusable alert logic should remain separate from strategy calculations whenever practical.

---

## Engineering Goals

This repository follows several engineering principles.

### Explicit Trading Logic

Trading conditions should be readable and traceable.

A signal should be explainable in terms of its component conditions rather than represented as unexplained boolean logic.

### Reusable Components

Common calculations and alert functionality should be reused where possible.

### Platform Separation

MQL4, MQL5, and Pine Script implementations are kept in clearly separated directories.

### Testable Conditions

Signal components should be designed so individual conditions can be tested and debugged independently.

### Consistent Naming

Similar concepts should use similar names across projects and platforms where practical.

### Documentation

Each significant project should document:

* purpose
* platform
* timeframe assumptions
* inputs
* signal rules
* alert rules
* screenshots
* limitations
* version history

---

## Project Documentation

Each major project should contain its own README.

Example:

```text
mql4/
└── indicators/
    └── sweep-zone-heiken-ashi/
        ├── README.md
        ├── src/
        └── screenshots/
```

A project README should ideally contain:

```text
Overview
Installation
Inputs
Signal Logic
Screenshots
Alerts
Known Limitations
Version History
```

---

## Screenshots

Screenshots and visual examples should be stored under:

```text
docs/screenshots/
```

or inside the related project directory.

For trading indicators, screenshots are particularly useful for explaining:

* signal locations
* zones
* cloud relationships
* trend conditions
* expected visual behavior

---

## Strategy Notes

Research notes can be stored under:

```text
docs/strategies/
```

These notes may document:

* hypotheses
* signal combinations
* filters
* failed experiments
* backtesting observations
* platform differences
* future improvements

Keeping research separate from production indicator code helps prevent experimental assumptions from becoming undocumented implementation decisions.

---

## Versioning

Individual projects may evolve independently.

When a project reaches a stable state, its README should document meaningful versions such as:

```text
v1.0
v1.1
v2.0
```

Changes should focus on behavior rather than arbitrary file revisions.

Examples:

* new filter added
* signal formula changed
* alert duplication fixed
* MQL5 port added
* Pine Script version updated
* performance optimized

---

## Roadmap

* [ ] Add current MQL4 indicators
* [ ] Add current MQL5 tools
* [ ] Add TradingView / Pine Script indicators
* [ ] Document Sweep Zone + Heiken Ashi logic
* [ ] Document Ichimoku signal logic
* [ ] Add screenshots and examples
* [ ] Extract reusable MQL utilities
* [ ] Add reusable Pine Script libraries
* [ ] Add project-level READMEs
* [ ] Add version history
* [ ] Add backtesting notes where appropriate

---

## Disclaimer

All software, indicators, strategies, scripts, examples, and documentation in this repository are provided for **software development, research, testing, and educational purposes**.

They are not financial advice, investment advice, or a guarantee of trading performance.

Trading leveraged financial instruments involves substantial risk.

Users are responsible for independently validating any strategy, indicator, signal, or automated system before using it in live trading.

---

## Author

**Hossein Azad**

Senior Full-Stack Engineer
Backend Architecture & Technical Leadership

[GitHub](https://github.com/azadone) · [LinkedIn](https://www.linkedin.com/in/hossein-azad)
