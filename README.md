# korea-stock

`korea-stock` is an asynchronous Rust library of typed adapters for Korean brokerage APIs and Korean-equity perpetual futures markets. It covers Korea Investment & Securities (KIS), Toss Securities, and 16 global venues that list Korean large-cap perpetual contracts.

The library groups adapters into two areas: `domestic` for KIS and Toss, and `global` for the perpetual venues. Venue APIs have different authentication, signatures, and order models, so the global adapters do not force a shared trading trait. They share the `KrStock` instrument vocabulary instead.

## Use the library

The crate uses Rust 2021 and requires Rust 1.75 or later. For a consumer project next to the checkout, add it as a path dependency and adjust the relative path to match your workspace:

```toml
[dependencies]
korea-stock = { path = "../korea-stock" }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

The Rust crate name uses an underscore in imports: `korea_stock`.

### Read a KIS domestic quote

Set the KIS environment variables, then create a client and choose a market. `Market::Krx`, `Market::Nxt`, and `Market::Unified` select KRX, NXT, or unified quotes.

```rust
use korea_stock::{KisClient, KisConfig, Market};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = KisClient::new(KisConfig::from_env()?)?;
    let quote = client
        .domestic_stock()
        .current_price("005930", Market::Krx)
        .await?;

    println!("Samsung Electronics: {}", quote.stck_prpr);
    Ok(())
}
```

### Read a public global perpetual-market quote

Public market data does not require venue credentials. For example, Binance's premium index provides mark-price and funding information for the Samsung instrument:

```rust
use korea_stock::global::binance::{BinanceClient, BinanceConfig, SAMSUNG};

let client = BinanceClient::new(BinanceConfig::public())?;
let index = client.market().premium_index(SAMSUNG).await?;
println!("{index:?}");
```

## Adapter coverage

### Domestic brokers

**KIS** provides typed request and response structures for four API domains and 31 TR types, plus:

- Domestic and overseas stock and futures/options queries and trading operations.
- WebSocket trade, order-book, expected execution, market-operation, member-firm, program-trading, and execution-notification feeds.
- Automatic AES-256-CBC decryption for encrypted real-time messages.
- KRX, NXT, and unified-market selection for supported quote, order, and real-time paths.
- Real and mock environment selection through `KIS_ENV`, automatic TR ID mapping, token management, rate limiting, retries, and cursor helpers for paginated `*_all` requests.
- `raw_call` for a KIS TR that does not yet have a typed wrapper.

**Toss** implements 20 typed endpoints covering quotes, instrument and market information, accounts, assets, orders, and order information. Its adapter handles OAuth2 client credentials, token caching and refresh, HTTP-status-based response envelopes, account-scoped requests, and 429-aware retries.

### Global Korean-equity perpetual venues

The global group covers 12 centralized exchanges and four decentralized exchanges:

- CEX: Binance, Bybit, Bitget, KuCoin, Gate.io, BingX, MEXC, HTX, Phemex, Bitunix, Toobit, and WEEX.
- DEX: Hyperliquid, Lighter, Aster, and Pacifica.

Public market-data paths have been live-checked, while trading signatures are tested with offline vectors. The repository reports no live order history. Use a venue's testnet and verify its configuration before considering any real order.

## Configuration

### KIS

| Variable | Purpose |
| --- | --- |
| `KIS_APP_KEY` / `KIS_APP_SECRET` | KIS application credentials. |
| `KIS_ACCOUNT_NO` | First eight digits of the account number. |
| `KIS_ACCOUNT_PRODUCT` | Last two digits of the account product code, such as `01`. |
| `KIS_ENV` | `real` or `mock`; defaults to `mock`. |

### Toss

| Variable | Purpose |
| --- | --- |
| `TOSS_CLIENT_ID` / `TOSS_CLIENT_SECRET` | Toss API client credentials. |
| `TOSS_BASE_URL` | Optional API base URL; defaults to `https://openapi.tossinvest.com`. |
| `TOSS_RATE_LIMIT` | Optional client-side global request cap in requests per second. |

Keep credentials out of source control. Public quote examples do not need exchange keys; authenticated account or trading calls do.

## Project structure

```text
src/
├── lib.rs                 # Public crate API and re-exports
├── kr_stock.rs            # Shared Korean-equity instrument identifiers
├── ratelimit.rs           # Shared rate limiter
├── domestic/
│   ├── kis/               # KIS auth, client, stock, futures/options, and WebSocket APIs
│   └── toss/              # Toss auth, client, market data, account, and order APIs
└── global/
    ├── binance/           # Venue-specific config, client, market, and trading modules
    ├── bybit/             # One adapter per venue, with venue-specific signing
    └── ...
examples/                  # Broker examples and venue quote/order probes
docs/                      # API references, designs, venue coverage, and plans
```

## Tests and live integrations

Run the unit suite with:

```bash
cargo test
```

Ignored integration tests require credentials and network access:

```bash
cargo test --test integration -- --ignored
```

Most integration tests are read-only. One KIS `live_order_unfilled_cycle` scenario is explicitly guarded by `KIS_LIVE_ORDER_TEST=1` and is limited to market hours; it can submit a real order and attempts best-effort cancellation if the cycle fails. Do not set that guard unless you intend to test with a real brokerage account and understand the risk. Read each test and the corresponding specification before running credentialed integration checks.

## Documentation

- [`docs/specs/`](docs/specs/): adapter and venue design documents.
- [`docs/plans/`](docs/plans/): KIS implementation plans.
- [`docs/research/`](docs/research/): venue research and adapter contracts.
- [`docs/kis-api/`](docs/kis-api/): KIS TR reference and real-time WebSocket documentation.
- [`docs/toss-api/`](docs/toss-api/): Toss API specification and endpoint summary.
- [`docs/venues.md`](docs/venues.md): global venue implementations, signing, coverage, and configuration.

## License

MIT
