# Quantum DEX 🌌

## Next-Generation Decentralized Trading Platform on Stacks

[![Clarity Version](https://img.shields.io/badge/Clarity-3-blue.svg)](https://docs.stacks.co/clarity)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen.svg)](tests/)

## Overview

Quantum DEX is a revolutionary Automated Market Maker (AMM) protocol built on the Stacks blockchain, leveraging quantum-inspired optimization algorithms and advanced mathematical models to deliver unparalleled trading efficiency. The platform features adaptive liquidity curves, MEV-resistant architecture, zero-knowledge proof integrations, and autonomous yield optimization that dynamically adjusts to market conditions.

### Key Features

🔮 **Quantum-Inspired Algorithms** - Advanced mathematical optimization for minimal slippage  
⚡ **Flash Loans** - Uncollateralized loans with instant settlement  
🏛️ **Decentralized Governance** - Community-driven protocol governance  
🌾 **Yield Farming** - Sophisticated reward distribution mechanisms  
📊 **Time-Weighted Average Price (TWAP) Oracles** - Built-in price discovery  
🔒 **Emergency Controls** - Circuit breakers for enhanced security  
🔄 **Multi-hop Swaps** - Complex routing for optimal execution  
💰 **Liquidity Mining** - Incentivized market making  

## Architecture

### Core Components

```text
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Pool Manager  │    │  Trading Engine │    │ Governance Hub  │
│                 │    │                 │    │                 │
│ • Pool Creation │    │ • Swap Execution│    │ • Voting Power  │
│ • Liquidity Mgmt│    │ • Price Calc    │    │ • Proposals     │
│ • Fee Collection│    │ • Slippage Ctrl │    │ • Delegation    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
         ┌─────────────────────────────────────────────────┐
         │              Flash Loan System                  │
         │                                                 │
         │ • Instant Liquidity    • Callback Execution    │
         │ • Fee Management       • Security Validation   │
         └─────────────────────────────────────────────────┘
```

### Protocol Constants

| Parameter | Value | Description |
|-----------|--------|-------------|
| Default Trading Fee | 0.30% | Standard fee for swaps |
| Protocol Fee | 0.50% | Fee collected by protocol |
| Flash Loan Fee | 0.10% | Fee for flash loans |
| Max Price Impact | 2.00% | Maximum allowed price impact |
| Oracle Validity | 25 minutes | TWAP oracle staleness threshold |

## Smart Contract Functions

### Pool Management

#### `create-pool`

Creates a new liquidity pool with initial funding.

```clarity
(define-public (create-pool 
  (token-x <ft-trait>) 
  (token-y <ft-trait>) 
  (initial-x uint) 
  (initial-y uint)
))
```

#### `add-liquidity`

Adds liquidity to an existing pool and mints LP tokens.

```clarity
(define-public (add-liquidity 
  (pool-id uint) 
  (token-x <ft-trait>) 
  (token-y <ft-trait>) 
  (amount-x uint) 
  (amount-y uint) 
  (min-shares uint)
))
```

### Trading Functions

#### `swap-exact-x-for-y`

Executes a swap with exact input amount.

```clarity
(define-public (swap-exact-x-for-y 
  (pool-id uint) 
  (token-x <ft-trait>) 
  (token-y <ft-trait>) 
  (amount-x uint) 
  (min-y uint)
))
```

#### `multi-hop-swap`

Executes complex multi-pool swap routes for optimal pricing.

```clarity
(define-public (multi-hop-swap 
  (path (list 10 uint)) 
  (amount-in uint) 
  (min-amount-out uint)
))
```

### Flash Loan System

#### `flash-swap`

Provides instant liquidity through flash loans with callback execution.

```clarity
(define-public (flash-swap 
  (pool-id uint) 
  (token-x <ft-trait>) 
  (token-y <ft-trait>) 
  (amount-x uint) 
  (callback-contract principal)
))
```

### Yield Farming

#### `stake-in-farm`

Stakes LP tokens in yield farming pools for additional rewards.

```clarity
(define-public (stake-in-farm 
  (pool-id uint) 
  (amount uint)
))
```

### Read-Only Functions

#### `get-pool-details`

Returns comprehensive pool information including reserves, fees, and metrics.

#### `calculate-swap-output`

Calculates expected output for a given swap without executing.

#### `get-twap-price`

Returns time-weighted average price with staleness validation.

#### `calculate-rewards`

Computes pending yield farming rewards for a staker.

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 1000 | `ERR-NOT-AUTHORIZED` | Insufficient permissions |
| 1001 | `ERR-INSUFFICIENT-BALANCE` | Insufficient token balance |
| 1002 | `ERR-POOL-ALREADY-EXISTS` | Pool already exists |
| 1003 | `ERR-POOL-NOT-FOUND` | Pool does not exist |
| 1004 | `ERR-INVALID-PAIR` | Invalid token pair |
| 1005 | `ERR-ZERO-LIQUIDITY` | Zero liquidity provided |
| 1006 | `ERR-PRICE-IMPACT-HIGH` | Price impact exceeds threshold |
| 1007 | `ERR-EXPIRED` | Transaction expired |
| 1008 | `ERR-MIN-TOKENS` | Below minimum token threshold |
| 1009 | `ERR-FLASH-LOAN-FAILED` | Flash loan repayment failed |
| 1010 | `ERR-ORACLE-STALE` | Price oracle data is stale |
| 1011 | `ERR-SLIPPAGE-TOO-HIGH` | Slippage exceeds tolerance |

## Development Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)

### Installation

```bash
# Clone the repository
git clone https://github.com/manuel-ebuka/quantum-dex.git
cd quantum-dex

# Install dependencies
npm install

# Verify Clarinet installation
clarinet --version
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage and cost analysis
npm run test:report

# Watch mode for development
npm run test:watch

# Check contracts without tests
clarinet check
```

### Development Workflow

1. **Contract Development**

   ```bash
   # Edit contracts in contracts/
   # Main contract: contracts/quantum-dex.clar
   ```

2. **Testing**

   ```bash
   # Write tests in tests/quantum-dex.test.ts
   # Run tests frequently during development
   npm test
   ```

3. **Deployment Preparation**

   ```bash
   # Format code
   clarinet fmt
   
   # Final contract check
   clarinet check
   
   # Generate deployment plans
   clarinet deployments generate --devnet
   ```

## Testing

The project uses [Vitest](https://vitest.dev/) with the Clarinet SDK for comprehensive testing.

### Test Structure

```typescript
import { describe, expect, it } from "vitest";

describe("Pool Management", () => {
  it("should create new pool with initial liquidity", () => {
    // Test implementation
  });
  
  it("should add liquidity to existing pool", () => {
    // Test implementation
  });
});

describe("Trading Functions", () => {
  it("should execute swap with proper slippage protection", () => {
    // Test implementation
  });
});
```

### Running Specific Tests

```bash
# Run specific test file
npx vitest run tests/quantum-dex.test.ts

# Run tests matching pattern
npx vitest run --grep "pool"

# Debug mode
npx vitest run --reporter=verbose
```

## Deployment

### Network Configuration

The project supports deployment to multiple Stacks networks:

- **Devnet** - Local development (`settings/Devnet.toml`)
- **Testnet** - Public testing (`settings/Testnet.toml`)
- **Mainnet** - Production (`settings/Mainnet.toml`)

### Deploy to Devnet

```bash
# Generate deployment plan
clarinet deployments generate --devnet

# Apply deployment
clarinet deployments apply --devnet
```

### Deploy to Testnet

```bash
# Configure testnet settings
clarinet deployments generate --testnet

# Deploy to testnet
clarinet deployments apply --testnet
```

## Security Considerations

⚠️ **Important Security Features:**

1. **Reentrancy Protection** - State updates before external calls
2. **Integer Overflow Protection** - Safe arithmetic operations
3. **Access Control** - Owner-only administrative functions
4. **Price Impact Limits** - Maximum 2% price impact threshold
5. **Flash Loan Validation** - Immediate repayment verification
6. **Emergency Shutdown** - Circuit breaker mechanism

## Gas Optimization

The contract is optimized for minimal transaction costs:

- **Efficient Storage** - Minimal map operations
- **Batch Operations** - Combined state updates
- **Read-Only Caching** - Reduced contract calls
- **Mathematical Precision** - Optimized calculations

## Contributing

We welcome contributions to Quantum DEX! Please follow these guidelines:

### Development Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Write comprehensive tests
4. Ensure all tests pass (`npm test`)
5. Format code (`clarinet fmt`)
6. Commit changes (`git commit -m 'Add amazing feature'`)
7. Push to branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

### Code Standards

- Follow [Clarity style guide](https://docs.stacks.co/clarity/style-guide)
- Maintain test coverage above 90%
- Add comprehensive documentation
- Use meaningful variable names
- Include error handling

## Roadmap

### Phase 1: Core AMM ✅

- [x] Basic pool creation and management
- [x] Swap functionality with slippage protection
- [x] Liquidity provision and removal
- [x] Fee collection mechanism

### Phase 2: Advanced Features 🚧

- [ ] Flash loan implementation
- [ ] Multi-hop routing optimization
- [ ] TWAP oracle integration
- [ ] Yield farming rewards

### Phase 3: Governance 📋

- [ ] Governance token distribution
- [ ] Voting mechanism implementation
- [ ] Parameter adjustment proposals
- [ ] Community treasury management

### Phase 4: Optimization ⚡

- [ ] Gas cost optimization
- [ ] Advanced AMM curves
- [ ] Cross-chain bridge integration
- [ ] MEV protection mechanisms

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Stacks Foundation** - For the Clarity language and ecosystem
- **Clarinet Team** - For excellent development tooling
- **DeFi Community** - For inspiration and feedback
- **Quantum Computing Research** - For algorithmic insights

---

## ⚡ Built with Clarity on Stacks - The Bitcoin Layer for Smart Contracts ⚡

### Quantum DEX: Where quantum-inspired algorithms meet decentralized finance
