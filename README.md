# C++ Order Book Simulator

A limit order book and matching engine in C++17 with price-time priority, partial fills, and Limit, Market, IOC and FOK orders. It comes with an interactive CLI and a GoogleTest suite (15 tests).

## Features

- **Order types:** Limit, Market, IOC (immediate-or-cancel), FOK (fill-or-kill)
- **Matching:** price-time priority (best price first, then oldest order), partial fills across several resting orders
- **Cancellation:** by order ID, through a hash-map lookup and lazy deletion
- **Market data:** best bid/ask, spread, mid-price, top-N depth per side
- **Trade log:** every execution is recorded with price, quantity and both order IDs

## Design

| Component | Structure | Cost |
|---|---|---|
| Bid book | max-heap (`std::priority_queue`) | O(log n) insert |
| Ask book | min-heap (`std::priority_queue`) | O(log n) insert |
| Order index | `std::unordered_map<int, shared_ptr<Order>>` | O(1) lookup |
| Trade history | `std::vector<Trade>` | O(1) append |

**Lazy deletion.** You can't remove an element from the middle of a heap cheaply. So a cancel marks the order inactive (O(1) through the hash map), and the matcher pops and throws away inactive orders when they reach the top. The cost is memory: cancelled orders stay in the heap until matching reaches them.

## Limitations (what a production book does differently)

- **Prices are `double`s** compared with an epsilon. Real engines use integer ticks so that price equality is exact.
- **Heaps instead of price levels.** Real books usually keep a sorted map of price → FIFO queue of orders. That makes depth queries and cancels cheap without lazy deletion.
- **Single-threaded, no benchmarks yet.** I haven't measured throughput or latency, so this README makes no performance claims.
- The CLI places limit orders only. Market, IOC and FOK are available through the `add_order` API (see the tests).

## Build and run

Needs a C++17 compiler and GoogleTest.

```bash
make            # builds ./orderbook
./orderbook
```

```bash
make test       # builds and runs ./orderbook_tests
```

The Makefile looks for GoogleTest under Homebrew's path by default. Elsewhere, pass the prefix:

```bash
make test GTEST_PREFIX=/usr
```

## CLI

```
> BUY 100 105.5
Order 1: BUY 100 @ 105.50
> SELL 50 105
Order 2: SELL 50 @ 105.00
Trade 1: 50 @ 105.50 (Buy: 1, Sell: 2)
> BOOK
BIDS           ASKS
Qty | Price    Price | Qty
--------------------------------
50 | 105.50
```

Commands: `BUY <qty> <price>`, `SELL <qty> <price>`, `CANCEL <order_id>`, `BOOK`, `HELP`, `EXIT`.

## API

```cpp
#include "OrderBook.h"

OrderBook book;
book.add_order(OrderType::BUY, 105.50, 100);                                 // limit
book.add_order(OrderType::SELL, 0.0, 50, OrderExecutionType::MARKET);        // market
int id = book.add_order(OrderType::BUY, 104.00, 10, OrderExecutionType::IOC);
book.cancel_order(id);

double bid = book.get_best_bid();
double spread = book.get_spread();
auto depth = book.get_bid_depth(5);   // top 5 levels: {price, quantity}
```

## Tests

`tests/OrderBookTest.cpp` covers: full and partial fills, price priority, time priority, cancellation, multi-order fills, market orders with and without liquidity, IOC leaving no residual, FOK rejecting when it can't fill completely, best bid/ask, spread, and mid-price.

## Next

- Integer tick prices and a price-level book (`std::map<tick, std::deque<Order>>`)
- A Google Benchmark harness that reports throughput and p50/p99 latency, after which the numbers go here
- Replay of recorded order-flow data

## Author

Akshay Ashwin, CS & Business Systems, KJSCE Mumbai · [GitHub](https://github.com/akshay-ashwin) · [LinkedIn](https://www.linkedin.com/in/akshay-ashwin-83768028a/)
