> ### ⚠️ Design specification — not implemented
>
> **This repository contains a design document only. There is no source code here.**
>
> Everything below describes an intended architecture. Any performance figure, benchmark,
> latency target, throughput number or Sharpe ratio in this document is a **design target
> that has never been measured**, not a result. Installation and usage instructions
> describe files that do not exist in this repository.
>
> It is published as a specification and planning artefact. For systems that are actually
> built and tested, see
> **[low-latency-execution-systems](https://github.com/pranay123-stack/low-latency-execution-systems)**.

---

# NSE Equity HFT Market Making System

[![C++](https://img.shields.io/badge/C++-20-00599C?style=flat&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![NSE](https://img.shields.io/badge/NSE-CM-FF6600?style=flat)](https://www.nseindia.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A high-frequency trading market-making system for NSE Cash Market (Equity) segment with ultra-low latency execution and institutional-grade infrastructure.

---

## Overview

| Metric | Target |
|--------|--------|
| **Latency** | < 50 microseconds |
| **Throughput** | 10,000+ orders/sec |
| **Instruments** | NIFTY 50, NIFTY Next 50, F&O stocks |
| **Connectivity** | Co-location, NEAT Plus |

---

## Features

- **Ultra-Low Latency** - C++20 core with lock-free data structures
- **Market Making** - Two-sided quoting for liquid stocks
- **Statistical Arbitrage** - Pairs trading and index arbitrage
- **Smart Order Routing** - Optimal execution with minimal market impact
- **Co-location Ready** - NSE co-lo optimized architecture
- **Tick Data Processing** - Real-time tick-by-tick analysis
- **Risk Controls** - SEBI-compliant pre-trade risk checks

---

## Supported Instruments

| Category | Stocks | Liquidity |
|----------|--------|-----------|
| **NIFTY 50** | Top 50 by market cap | Highest |
| **NIFTY Next 50** | 51-100 by market cap | High |
| **F&O Stocks** | 180+ stocks in F&O | Medium-High |
| **Index ETFs** | NIFTYBEES, BANKBEES | High |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   NSE EQUITY HFT MARKET MAKING SYSTEM                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                      NSE CONNECTIVITY LAYER                            │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │ │
│  │  │  NEAT Plus  │  │   Tick by   │  │   Order     │  │   Trade     │  │ │
│  │  │   (Orders)  │  │    Tick     │  │ Broadcast   │  │ Broadcast   │  │ │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │ │
│  │         └────────────────┴────────┬───────┴─────────────────┘        │ │
│  └──────────────────────────────────┬┴──────────────────────────────────┘ │
│                                     ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         CORE ENGINE (C++)                              │ │
│  │                                                                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │ │
│  │  │  Order Book  │  │   Matching   │  │   Market     │                │ │
│  │  │  Manager     │  │   Engine     │  │   Data       │                │ │
│  │  │ (Lock-free)  │  │              │  │   Handler    │                │ │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                │ │
│  │         └─────────────────┴─────────────────┘                        │ │
│  │                           │                                           │ │
│  │  ┌────────────────────────▼───────────────────────────────────────┐  │ │
│  │  │                   STRATEGY LAYER                                │  │ │
│  │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐ │  │ │
│  │  │  │   Market   │  │   Stat     │  │   Index    │  │  Pairs   │ │  │ │
│  │  │  │   Making   │  │    Arb     │  │    Arb     │  │ Trading  │ │  │ │
│  │  │  └────────────┘  └────────────┘  └────────────┘  └──────────┘ │  │ │
│  │  └────────────────────────────────────────────────────────────────┘  │ │
│  └──────────────────────────────────┬───────────────────────────────────┘ │
│                                     ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                          RISK LAYER                                    │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │ │
│  │  │  Pre-Trade   │  │   Position   │  │   Exposure   │  │   Kill    │ │ │
│  │  │  Risk Check  │  │   Limits     │  │   Monitor    │  │  Switch   │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └───────────┘ │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Market Making Strategy

```
                    EQUITY MARKET MAKING

    ┌─────────────────────────────────────────────────────┐
    │              RELIANCE ORDER BOOK                     │
    │                                                      │
    │   Bid Side                      Ask Side             │
    │   ────────                      ────────             │
    │   2450.00 [████████] 5000       2450.10 [████████]  │
    │   2449.95 [██████] 3000         2450.15 [██████]    │
    │   2449.90 [████] 2000           2450.20 [████]      │
    │                                                      │
    │   Our Bid: 2449.95              Our Ask: 2450.15    │
    │   Spread Capture: ₹0.20 × Fill Rate = Profit       │
    └─────────────────────────────────────────────────────┘
```

---

## Project Structure

```
NSE-equity-HFT-market-making-system/
│
├── src/
│   ├── core/                      # C++ Core Engine
│   │   ├── orderbook/
│   │   │   ├── orderbook.hpp
│   │   │   ├── price_level.hpp
│   │   │   └── order.hpp
│   │   │
│   │   ├── matching/
│   │   │   └── matching_engine.hpp
│   │   │
│   │   ├── network/
│   │   │   ├── neat_plus.hpp
│   │   │   ├── multicast.hpp
│   │   │   └── tcp_client.hpp
│   │   │
│   │   └── utils/
│   │       ├── spsc_queue.hpp
│   │       ├── memory_pool.hpp
│   │       └── timestamp.hpp
│   │
│   ├── strategy/
│   │   ├── market_maker.cpp
│   │   ├── stat_arb.cpp
│   │   ├── index_arb.cpp
│   │   └── pairs_trading.cpp
│   │
│   ├── risk/
│   │   ├── pre_trade_risk.cpp
│   │   ├── position_manager.cpp
│   │   └── kill_switch.cpp
│   │
│   └── connectors/
│       └── nse/
│
├── python/
│   ├── backtester/
│   ├── analytics/
│   └── monitoring/
│
├── config/
├── tests/
├── CMakeLists.txt
└── README.md
```

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/pranay123-stack/NSE-equity-HFT-market-making-system.git
cd NSE-equity-HFT-market-making-system

# Build
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)

# Configure
cp config/config.example.yaml config/config.yaml

# Run simulation
./bin/market_maker --config config/config.yaml --mode simulation
```

---

## Configuration

```yaml
# config/config.yaml
exchange:
  segment: CM
  member_id: YOUR_MEMBER_ID
  neat_plus:
    host: nse-colo.example.com
    port: 9100

instruments:
  watchlist:
    - RELIANCE
    - TCS
    - HDFCBANK
    - INFY
    - ICICIBANK
  categories:
    - NIFTY50
    - NIFTYNEXT50

strategy:
  spread_bps: 2
  max_position_value: 10000000
  inventory_limit: 5000000

risk:
  max_order_value: 5000000
  max_daily_turnover: 100000000
  max_daily_loss: 500000
  position_limit_per_stock: 2000000
```

---

## Coming Soon

- [ ] Core C++ engine
- [ ] NEAT Plus connector
- [ ] Market making strategy
- [ ] Statistical arbitrage
- [ ] Index arbitrage
- [ ] Risk management

---

## Compliance

This system is designed to comply with:
- SEBI algorithmic trading guidelines
- NSE co-location requirements
- Pre-trade risk check mandates
- Circuit breaker protocols

---

## Risk Warning

**Equity trading involves risk of loss.** Market making requires significant capital and can result in losses during volatile markets. Only for qualified institutional participants.

---

## License

MIT License

---

## Contact

**Pranay** - HFT Developer

[![GitHub](https://img.shields.io/badge/GitHub-pranay123--stack-181717?style=flat&logo=github)](https://github.com/pranay123-stack)
