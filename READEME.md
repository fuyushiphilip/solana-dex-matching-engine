# Solana DEX Matching Engine

A simplified on-chain order matching engine for Perpetual/DEX trading, optimized for Solana's parallel transaction execution model. This project demonstrates high-frequency matching with FIFO/price-time priority, partial fills, and efficient event queue design.

## Overview

This repository implements a simplified version of a decentralized exchange (DEX) matching engine for perpetual futures on Solana. It focuses on core functionalities like orderbook management and matching logic, leveraging Solana's strengths in low-latency, high-throughput environments. Even in its simplified form, this showcases Solana's suitability for high-frequency trading (HFT) due to its parallel processing, non-overlapping account model, and ability to handle thousands of transactions per second without congestion.

**Why Solana for High-Frequency Matching?**  
Solana's architecture allows for parallel execution of non-conflicting transactions, enabling multiple trades to process simultaneously without locking the entire orderbook. This results in sub-second matching times, low fees (~$0.00025 per tx), and scalability far beyond Ethereum's sequential model—making it ideal for DEXes where speed and cost efficiency are critical.

## Key Features

- **Orderbook Account Layout**: Efficient on-chain storage using slabs or balanced trees for bids (sorted descending by price) and asks (sorted ascending). Minimizes reallocations and compute units.
- **FIFO / Price-Time Priority**: Orders are matched first by best price, then by submission time (first-in-first-out for ties), ensuring fair execution.
- **Partial Fills**: Supports incomplete order matching, updating quantities without full removal until exhausted.
- **Event Queue Design**: A dedicated queue for logging matches, cancellations, and events, compatible with Solana's crank mechanism for off-chain processing and UI updates.
- **Simplified Scope**: Focuses on a single trading pair (e.g., SOL/USDC perpetual). No advanced features like leverage or liquidations.

## Tech Stack

- **Blockchain**: Solana
- **Language**: Rust (with Anchor framework for program development)
- **Testing**: Solana Program Test framework
- **Client Interaction**: TypeScript with @solana/web3.js (optional examples provided)

## Installation and Setup

### Prerequisites
- Rust (latest stable version)
- Solana CLI (v1.18+)
- Anchor CLI (v0.30+)
- Node.js (for client scripts)

### Steps
1. Clone the repository:
   ```
   git clone https://github.com/yourusername/solana-dex-matching-engine.git
   cd solana-dex-matching-engine
   ```

2. Install dependencies:
   ```
   anchor build
   ```

3. Deploy to Devnet (or local validator):
   ```
   anchor deploy
   ```

4. Run tests:
   ```
   anchor test
   ```

## Usage

### Initializing the Market
Use the `InitializeMarket` instruction to create the market account, orderbook, and event queue.

### Placing an Order
Submit `PlaceOrder` with price, quantity, side (buy/sell), and owner.

### Matching Orders
Invoke `MatchOrders` (or use a crank) to process matches against the orderbook.

Example client script (TS):
```typescript
import { Connection, Keypair, PublicKey } from '@solana/web3.js';
import { Program } from '@coral-xyz/anchor';

// Connect to Solana devnet
const connection = new Connection('https://api.devnet.solana.com');

// Load your program (replace with your program ID)
const programId = new PublicKey('YourProgramIdHere');
const program = new Program(idl, programId); // Assuming IDL is loaded

// Example: Place a buy order
async function placeBuyOrder() {
  const market = new PublicKey('MarketAccountPubkey');
  await program.methods.placeOrder({
    side: { buy: {} },
    price: 100, // In lamports or scaled
    quantity: 10,
  })
  .accounts({ market, orderbook: /*...*/ })
  .rpc();
}
```

For full details, see the [programs](./programs) directory.

## Architecture Diagram

```mermaid
flowchart TD
    A[Client] -->|PlaceOrder| B[Market Account]
    B --> C[Orderbook: Bids/Asks Slabs]
    A -->|MatchOrders (Crank)| D[Matching Logic]
    D -->|Partial Fills| C
    D -->|Events| E[Event Queue]
    E --> F[Off-chain Indexer/UI]
```

## Contributing

Contributions are welcome! Fork the repo, create a branch, and submit a PR. Focus on improvements like optimizations for compute budget or additional tests.

## License

MIT License. See [LICENSE](./LICENSE) for details.

---

Designed a simplified on-chain order matching engine optimized for Solana’s parallel transaction execution model.
