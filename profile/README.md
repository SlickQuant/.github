# SlickQuant

**Open-source building blocks for algorithmic trading.**

We build software for market data, exchange simulation, and order execution,
along with the messaging, networking, and observability tools underneath.
Modern C++ is at the core, with Python interoperability and components for web
and desktop trading interfaces.

Use the libraries independently or combine them into a trading system.
Premium subscriptions add CME and ICE trading, simulation, and live market data
through licensed compiled libraries for slick-trader and slick-sim, with ongoing
updates and integration support.

[Website](https://www.slickquant.com) · [Trading systems](#trading-systems) · [Premium venues](#premium-venues) · [Exchange SDKs](#exchange-sdks) · [Infrastructure](#infrastructure) · [Python](#python-interoperability) · [Get involved](#get-involved)

## Trading systems

| Project | Latest release | What it does |
| --- | --- | --- |
| [slick-trader](https://github.com/SlickQuant/slick-trader) | [![Latest release of slick-trader](https://img.shields.io/github/v/release/SlickQuant/slick-trader?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-trader/releases/latest) | Multi-broker trading engine with strategy plugins, position tracking, pre-trade risk checks, and a live dashboard. Premium adds CME and ICE order entry and live market data. |
| [slick-sim](https://github.com/SlickQuant/slick-sim) | [![Latest release of slick-sim](https://img.shields.io/github/v/release/SlickQuant/slick-sim?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-sim/releases/latest) | Exchange simulator with a FIFO matching engine, optional live market data, and venue-compatible APIs for testing trading clients. Premium adds live CME MDP 3.0 and ICE iMpact feeds, plus venue-native protocol simulation. |
| [slick-orderbook](https://github.com/SlickQuant/slick-orderbook) | [![Latest release of slick-orderbook](https://img.shields.io/github/v/release/SlickQuant/slick-orderbook?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-orderbook/releases/latest) | C++ order books for aggregated price levels and individual orders across multiple instruments. |
| [slick-stacker](https://github.com/SlickQuant/slick-stacker) | [![Latest release of slick-stacker](https://img.shields.io/github/v/release/SlickQuant/slick-stacker?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-stacker/releases/latest) | Maintains a ladder of orders around a target quote as acknowledgements, fills, cancels, and rejects arrive. |
| [slick-ladder](https://github.com/SlickQuant/slick-ladder) | [![Latest release of slick-ladder](https://img.shields.io/github/v/release/SlickQuant/slick-ladder?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-ladder/releases/latest) | Price ladder UI for web, WASM, and desktop, with aggregated and Market-By-Order views. |

## Premium venues

The core projects remain open source. Premium subscriptions cover both
slick-trader and slick-sim through licensed compiled libraries. Subscribe to CME,
ICE, or the CME + ICE bundle, with monthly or annual billing.

| Venue | Trading with slick-trader | Simulation with slick-sim |
| --- | --- | --- |
| CME | iLink 3 order entry, amendment and cancellation; MDP 3.0 price levels, order-by-order updates and trades; instrument discovery and trading status; feed and session recovery; persisted working orders and fill journaling. | Uses a live CME MDP 3.0 market data feed to build an order-by-order book for simulated execution; simulated iLink 3 sessions per market segment; MDP 3.0 multicast publishing with incremental A/B feeds, MBO/MBP snapshots and instrument definitions. |
| ICE | Binary Order Entry (BOE); Binary Utility Service (BUS) gateway and instrument discovery; iMpact full-order-depth data, price levels, trades and status; snapshot and session recovery; persisted working orders and fill journaling. | Uses a live ICE iMpact market data feed to build a full-order-depth book for simulated execution; simulated BUS discovery, Binary Order Gateway sessions and BOE order entry for outright futures; iMpact multicast publishing and snapshots. |

The CME subscription includes compiled libraries for `slick-trader-cme` and
`slick-sim-cme`; the ICE subscription includes `slick-trader-ice` and
`slick-sim-ice`. Delivery includes public headers and integration examples;
implementation source code is not included.

A valid runtime license is required to use the Premium integrations. Your
subscription includes license renewals, updates and integration support for
your selected venues. Cancel anytime: your license remains valid through the
end of your paid period, and continued use requires renewal.

Live feeds require your own venue market data access. All execution in slick-sim
is simulated. It does not place orders on CME or ICE or model your trades'
impact on the live market.

[See Premium features and pricing](https://slickquant.com/#premium).

To [request a Premium license](https://slickquant.com/#premium), open the request
form on our website and choose your venue and billing preference, then enter
your email address. We'll follow up to arrange payment, compiled library
delivery and your runtime license.
Premium subscriptions are separate from open-source sponsorship.

## Exchange SDKs

C++ clients for trading, market data, and account access.

| Project | Latest release | Integration |
| --- | --- | --- |
| [alpaca-cpp](https://github.com/SlickQuant/alpaca-cpp) | [![Latest release of alpaca-cpp](https://img.shields.io/github/v/release/SlickQuant/alpaca-cpp?sort=date&display_name=tag)](https://github.com/SlickQuant/alpaca-cpp/releases/latest) | Alpaca Trading and Market Data APIs, with streaming support. |
| [coinbase-advanced-cpp](https://github.com/SlickQuant/coinbase-advanced-cpp) | [![Latest release of coinbase-advanced-cpp](https://img.shields.io/github/v/release/SlickQuant/coinbase-advanced-cpp?sort=date&display_name=tag)](https://github.com/SlickQuant/coinbase-advanced-cpp/releases/latest) | Coinbase Advanced Trade REST and WebSocket APIs. |
| [hyperliquid-cpp](https://github.com/SlickQuant/hyperliquid-cpp) | [![Latest release of hyperliquid-cpp](https://img.shields.io/github/v/release/SlickQuant/hyperliquid-cpp?sort=date&display_name=tag)](https://github.com/SlickQuant/hyperliquid-cpp/releases/latest) | Hyperliquid REST and WebSocket APIs, with native EIP-712 signing. |

## Infrastructure

Reusable libraries for applications where throughput, latency, and memory
behavior matter, including applications outside trading.

| Project | Latest release | What it does |
| --- | --- | --- |
| [slick-queue](https://github.com/SlickQuant/slick-queue) | [![Latest release of slick-queue](https://img.shields.io/github/v/release/SlickQuant/slick-queue?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-queue/releases/latest) | Lock-free multi-producer, multi-consumer queues with optional shared memory. |
| [slick-stream-buffer](https://github.com/SlickQuant/slick-stream-buffer) | [![Latest release of slick-stream-buffer](https://img.shields.io/github/v/release/SlickQuant/slick-stream-buffer?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-stream-buffer/releases/latest) | Lock-free byte streams that publish message records from one producer to multiple consumers. |
| [slick-stream-buffer-multiplexer](https://github.com/SlickQuant/slick-stream-buffer-multiplexer) | [![Latest release of slick-stream-buffer-multiplexer](https://img.shields.io/github/v/release/SlickQuant/slick-stream-buffer-multiplexer?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-stream-buffer-multiplexer/releases/latest) | Combines multiple producer streams into one ordered stream for multiple consumers. |
| [slick-shm](https://github.com/SlickQuant/slick-shm) | [![Latest release of slick-shm](https://img.shields.io/github/v/release/SlickQuant/slick-shm?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-shm/releases/latest) | Cross-platform shared memory for C++. |
| [slick-dynamic-buffer](https://github.com/SlickQuant/slick-dynamic-buffer) | [![Latest release of slick-dynamic-buffer](https://img.shields.io/github/v/release/SlickQuant/slick-dynamic-buffer?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-dynamic-buffer/releases/latest) | Boost.Asio DynamicBuffer adapters for Slick buffer backends. |
| [slick-net](https://github.com/SlickQuant/slick-net) | [![Latest release of slick-net](https://img.shields.io/github/v/release/SlickQuant/slick-net?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-net/releases/latest) | HTTP, HTTPS, and WebSocket clients built on Boost.Beast. |
| [slick-socket](https://github.com/SlickQuant/slick-socket) | [![Latest release of slick-socket](https://img.shields.io/github/v/release/SlickQuant/slick-socket?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-socket/releases/latest) | TCP and UDP multicast networking. |
| [slick-object-pool](https://github.com/SlickQuant/slick-object-pool) | [![Latest release of slick-object-pool](https://img.shields.io/github/v/release/SlickQuant/slick-object-pool?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-object-pool/releases/latest) | Lock-free object pooling for predictable allocation behavior. |
| [slick-logger](https://github.com/SlickQuant/slick-logger) | [![Latest release of slick-logger](https://img.shields.io/github/v/release/SlickQuant/slick-logger?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-logger/releases/latest) | Asynchronous logging with deferred formatting, multiple sinks, and shared-memory support. |
| [slick-perfmon](https://github.com/SlickQuant/slick-perfmon) | [![Latest release of slick-perfmon](https://img.shields.io/github/v/release/SlickQuant/slick-perfmon?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-perfmon/releases/latest) | Latency instrumentation with statistics and collection in a background thread or separate process. |

## Python interoperability

Share queues and byte streams between Python and C++ processes through shared
memory:

- [slick-queue-py](https://github.com/SlickQuant/slick-queue-py) [![Latest release of slick-queue-py](https://img.shields.io/github/v/release/SlickQuant/slick-queue-py?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-queue-py/releases/latest) — multi-producer, multi-consumer queues.
- [slick-stream-buffer-py](https://github.com/SlickQuant/slick-stream-buffer-py) [![Latest release of slick-stream-buffer-py](https://img.shields.io/github/v/release/SlickQuant/slick-stream-buffer-py?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-stream-buffer-py/releases/latest) — single-producer, multi-consumer byte streams.
- [slick-stream-buffer-multiplexer-py](https://github.com/SlickQuant/slick-stream-buffer-multiplexer-py) [![Latest release of slick-stream-buffer-multiplexer-py](https://img.shields.io/github/v/release/SlickQuant/slick-stream-buffer-multiplexer-py?sort=date&display_name=tag)](https://github.com/SlickQuant/slick-stream-buffer-multiplexer-py/releases/latest) — multiple producer streams with a shared ordering point.

See each project's README for compatible versions, memory layouts, and platform
requirements.

## Get involved

Start with a project's README for installation, examples, and current status.
Bug reports, documentation improvements, focused pull requests, and reproducible
benchmarks are welcome in the relevant repository. For performance reports,
include the workload, hardware, compiler, and build settings.

Each repository documents its own license and dependencies.

[Explore all repositories](https://github.com/orgs/SlickQuant/repositories) · [Sponsor SlickQuant](https://github.com/sponsors/SlickQuant)
