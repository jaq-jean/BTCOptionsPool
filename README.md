# BTCOptionsPool

BTCOptionsPool is a cross-chain AMM liquidity pool for Bitcoin options trading on Stacks. This decentralized protocol enables users to create, trade, and exercise Bitcoin options while providing automated market making functionality through liquidity pools.

## Features

### Core Options Trading
- **Create Options**: Support for both call and put Bitcoin options with customizable strike prices, expiry blocks, and premiums
- **Buy Options**: Users can purchase options by paying premiums to option creators
- **Exercise Options**: Option holders can exercise their rights at or after expiry
- **Position Tracking**: Comprehensive tracking of user positions across multiple options

### Automated Market Making (AMM)
- **Liquidity Pools**: Create and manage liquidity pools for Bitcoin options trading
- **Add/Remove Liquidity**: Liquidity providers can contribute to pools and earn fees
- **Token Swapping**: AMM-style token swaps with automated pricing
- **Fee Collection**: Built-in 1% fee structure (100 basis points) for sustainable protocol operation

### SIP-010 Token Implementation
- **Native Token**: BTC Options Token (BTCOPT) with 6 decimal places
- **Full SIP-010 Compliance**: Transfer, balance checking, and metadata functions
- **Seamless Integration**: Compatible with Stacks ecosystem wallets and dApps

### Security & Administration
- **Owner Controls**: Administrative functions for protocol management
- **Pool Pausing**: Emergency pause/unpause functionality for individual pools
- **Fee Management**: Configurable protocol fee recipients

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity
- **Version**: 1.0.0
- **Token Standard**: SIP-010
- **Clarity Version**: 2
- **Epoch**: 2.5

### Smart Contract Architecture

The contract consists of several key components:

1. **Token Management**: SIP-010 compliant fungible token implementation
2. **Options Engine**: Core options creation, trading, and exercise logic
3. **AMM Protocol**: Automated market maker with liquidity pool management
4. **Fee System**: Integrated fee collection and distribution mechanism
5. **Access Control**: Owner-based administrative functions

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm (for additional tooling)
- Stacks wallet for testing

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd BTCOptionsPool
```

2. Navigate to the contract directory:
```bash
cd BTCOptionsPool_contract
```

3. Install dependencies:
```bash
npm install
```

4. Check contract syntax:
```bash
clarinet check
```

5. Run tests:
```bash
clarinet test
```

## Usage Examples

### Creating a Liquidity Pool

```clarity
;; Create a new liquidity pool with initial reserves
(contract-call? .BTCOptionsPool create-liquidity-pool u1000000 u2000000)
;; Returns pool-id if successful
```

### Creating a Bitcoin Option

```clarity
;; Create a call option with strike price 50000, expiring at block 100000
(contract-call? .BTCOptionsPool create-option
  u50000         ;; strike-price (50,000)
  u100000        ;; expiry-block
  "call"         ;; option-type
  u1000          ;; premium (1,000)
  u100000000     ;; btc-amount (1 BTC in satoshis)
)
```

### Buying an Option

```clarity
;; Buy 1 unit of option with ID 1
(contract-call? .BTCOptionsPool buy-option u1 u1)
```

### Adding Liquidity

```clarity
;; Add liquidity to pool 1
(contract-call? .BTCOptionsPool add-liquidity u1 u500000 u1000000)
```

### Token Swap

```clarity
;; Swap BTC for tokens in pool 1
(contract-call? .BTCOptionsPool swap-tokens u1 u100000 u190000)
```

## Contract Functions Documentation

### Public Functions

#### Options Management
- `create-option(strike-price, expiry-block, option-type, premium, btc-amount)`: Create a new Bitcoin option
- `buy-option(option-id, amount)`: Purchase an existing option by paying premium
- `exercise-option(option-id, amount)`: Exercise an option position

#### Liquidity Pool Management
- `create-liquidity-pool(initial-btc-amount, initial-token-amount)`: Initialize a new AMM pool
- `add-liquidity(pool-id, btc-amount, token-amount)`: Contribute liquidity to a pool
- `remove-liquidity(pool-id, liquidity-tokens)`: Remove liquidity from a pool
- `swap-tokens(pool-id, btc-in, min-tokens-out)`: Execute token swap through AMM

#### SIP-010 Token Functions
- `transfer(amount, from, to, memo)`: Transfer tokens between addresses
- `get-balance(who)`: Get token balance for an address
- `get-total-supply()`: Get total token supply

#### Administrative Functions
- `set-protocol-fee-recipient(new-recipient)`: Update fee recipient (owner only)
- `pause-pool(pool-id)`: Pause a specific pool (owner only)
- `unpause-pool(pool-id)`: Resume a paused pool (owner only)

### Read-Only Functions

- `get-option(option-id)`: Retrieve option details
- `get-pool(pool-id)`: Get liquidity pool information
- `get-user-position(user, option-id)`: Check user's option position
- `get-liquidity-position(user, pool-id)`: Get user's liquidity provider position
- `get-swap-amount(pool-id, btc-in)`: Calculate swap output amount
- `get-next-option-id()`: Get next available option ID
- `get-next-pool-id()`: Get next available pool ID

### Token Information Functions

- `get-name()`: Returns "BTC Options Token"
- `get-symbol()`: Returns "BTCOPT"
- `get-decimals()`: Returns 6
- `get-token-uri()`: Returns none

## Error Codes

The contract uses the following error codes:

- `u100`: Owner-only operation
- `u101`: Resource not found
- `u102`: Insufficient balance
- `u103`: Invalid amount
- `u104`: Option expired
- `u105`: Option not yet expired
- `u106`: Invalid strike price
- `u107`: Pool not found
- `u108`: Insufficient liquidity

## Deployment Guide

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`
2. Deploy using Clarinet:
```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

### Mainnet Deployment

1. Configure mainnet settings in `settings/Mainnet.toml`
2. Ensure thorough testing on testnet
3. Deploy to mainnet:
```bash
clarinet deployments generate --mainnet
clarinet deployments apply --mainnet
```

## Security Considerations

### Smart Contract Security
- **Access Control**: Administrative functions are restricted to contract owner
- **Input Validation**: All user inputs are validated before processing
- **Overflow Protection**: Arithmetic operations use Clarity's built-in overflow protection
- **State Consistency**: Contract state is maintained consistently across all operations

### Options Trading Risks
- **Expiry Management**: Options can only be exercised at or after expiry
- **Premium Requirements**: All option purchases require premium payment
- **Position Limits**: Users cannot exercise more than their available position
- **Price Oracle Dependency**: Current implementation uses simplified pricing model

### AMM Protocol Risks
- **Slippage Protection**: Minimum output amounts protect against excessive slippage
- **Liquidity Depth**: Pool reserves determine available liquidity
- **Fee Structure**: 1% trading fee impacts swap economics
- **Impermanent Loss**: Liquidity providers face standard AMM impermanent loss risks

### Recommended Security Practices
1. **Thorough Testing**: Test all functions extensively before mainnet deployment
2. **Gradual Rollout**: Start with smaller pools and gradually increase limits
3. **Monitoring**: Implement monitoring for unusual trading patterns
4. **Emergency Procedures**: Utilize pause functionality in case of issues
5. **Regular Audits**: Consider professional security audits before major releases

## Contributing

1. Fork the repository
2. Create a feature branch
3. Implement changes with appropriate tests
4. Submit a pull request with detailed description

## License

This project is licensed under the MIT License. See LICENSE file for details.

## Contact

For questions, issues, or contributions, please contact the development team or create an issue in the repository.