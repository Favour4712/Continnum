# Continuum

> **Real-time money streaming on Base.** Pay per second, cancel anytime, no intermediaries.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-FFDB1C.svg)](https://getfoundry.sh/)
[![Base Sepolia](https://img.shields.io/badge/Network-Base%20Sepolia-0052FF.svg)](https://base.org)

---

## 🌊 What is Continuum?

Continuum enables **continuous payment streams** on the blockchain. Instead of monthly salaries or fixed subscriptions, money flows every second—pay only for the exact time used, cancel instantly, and eliminate payment processors entirely.

### Perfect For
- 💼 **Salaries**: Employees earn every second they work
- 📱 **Subscriptions**: Pay-per-second for streaming services, SaaS tools
- 🎯 **Freelance Work**: Real-time compensation without invoicing delays
- 🤝 **Grants & Stipends**: Continuous funding for projects/researchers

---

## ✨ Key Features

- ⚡ **Real-Time Streaming**: Money flows per second, not per month
- 🛑 **Cancel Anytime**: Stop payments instantly, automatic refunds
- 🔒 **Non-Custodial**: Direct wallet-to-wallet, no middlemen
- ⛽ **Gas Efficient**: Optimized contracts minimize transaction costs
- 📊 **Transparent**: All streams are on-chain and verifiable

---

## 🏗️ Architecture

### Smart Contracts (Foundry)
```
src/
├── ContinuumStream.sol      # Individual payment stream logic
├── ContinuumFactory.sol     # Stream deployment factory
└── interfaces/
    └── IContinuumStream.sol # Standard stream interface
```

**Deployed Contracts** (Base Sepolia)
- `ContinuumFactory`: `[To be deployed]`
- Verified on BaseScan

---

## 🚀 Quick Start

### Prerequisites
- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- [Node.js](https://nodejs.org/) v18+
- Base Sepolia testnet ETH ([faucet](https://www.coinbase.com/faucets/base-ethereum-goerli-faucet))

### Installation

#### 1. Clone & Install Dependencies
```bash
git clone https://github.com/yourusername/continuum.git
cd continuum
forge install
```

#### 2. Set Up Environment
```bash
cp .env.example .env
# Add your private key and RPC URL
```

`.env` template:
```bash
BASE_SEPOLIA_RPC_URL=https://sepolia.base.org
PRIVATE_KEY=your_private_key_here
BASESCAN_API_KEY=your_basescan_api_key
```

#### 3. Build Contracts
```bash
forge build
```

#### 4. Run Tests
```bash
forge test
forge test -vvv  # Verbose output for debugging
```

#### 5. Deploy to Base Sepolia
```bash
forge script script/Deploy.s.sol --rpc-url base_sepolia --broadcast --verify
```

---

## 📖 Usage

### Creating a Stream (Solidity)

```solidity
// Deploy via factory
address stream = ContinuumFactory(factoryAddress).createStream{value: 1 ether}(
    recipientAddress,
    0.0001 ether  // Flow rate: 0.0001 ETH per second (~$0.25/hr at $2500 ETH)
);

// Start streaming
ContinuumStream(stream).startStream();
```

### Creating a Stream (Frontend)

```typescript
import { parseEther } from 'viem'

// Create stream with 1 ETH deposit, flowing at 0.0001 ETH/sec
const { hash } = await writeContract({
  address: FACTORY_ADDRESS,
  abi: factoryABI,
  functionName: 'createStream',
  args: [recipientAddress, parseEther('0.0001')],
  value: parseEther('1')
})
```

### Monitoring Stream Balance

```typescript
// Get available balance in real-time
const balance = await readContract({
  address: streamAddress,
  abi: streamABI,
  functionName: 'getAvailableBalance'
})

// Calculate time remaining
const timeRemaining = await readContract({
  address: streamAddress,
  abi: streamABI,
  functionName: 'getTimeRemaining'
})
```

### Withdrawing Funds

```solidity
// Recipient claims streamed funds
ContinuumStream(stream).withdraw();
```

---

## 🧪 Testing

### Run All Tests
```bash
forge test
```

### Test Coverage
```bash
forge coverage
```

### Gas Snapshots
```bash
forge snapshot
```

### Expected Coverage
- Stream creation & initialization
- Deposit handling
- Real-time streaming calculations
- Withdrawal mechanics
- Stream control (start/stop/cancel)
- Edge cases (zero balances, instant withdrawals)

---

## 📁 Project Structure

```
continuum/
├── src/
│   ├── ContinuumStream.sol       # Core streaming contract
│   ├── ContinuumFactory.sol      # Factory for stream deployment
│   └── interfaces/
│       └── IContinuumStream.sol  # Stream standard interface
├── test/
│   ├── ContinuumStream.t.sol     # Stream logic tests
│   └── ContinuumFactory.t.sol    # Factory tests
├── script/
│   └── Deploy.s.sol              # Deployment script
├── frontend/                      # React app (optional)
│   ├── src/
│   ├── public/
│   └── package.json
├── foundry.toml                   # Foundry config
├── .env.example                   # Environment template
└── README.md
```

---

## 🔐 Security

### Audit Status
⚠️ **Not yet audited** - This is an MVP. Do not use in production with real funds.

### Security Measures
- ✅ Reentrancy guards on withdrawals
- ✅ Integer overflow protection (Solidity 0.8+)
- ✅ Access control for sender/recipient actions
- ✅ Time-based calculation resilience

### Report Vulnerabilities
Found a bug? Please email: security@continuum.xyz (or open a private issue)

---

## 🛣️ Roadmap

### MVP (Current)
- [x] Core streaming contracts
- [x] Factory deployment pattern
- [x] Foundry test suite
- [ ] Base Sepolia deployment
- [ ] Basic frontend dashboard

### V1 (Next)
- [ ] ERC20 token support (USDC, DAI)
- [ ] Stream modification (adjust flow rate)
- [ ] Batch operations (manage multiple streams)
- [ ] ENS integration
- [ ] Mobile-responsive UI

### V2 (Future)
- [ ] Mainnet deployment (Base L2)
- [ ] Stream templates (salary/subscription presets)
- [ ] Notification system (low balance alerts)
- [ ] API for third-party integrations
- [ ] DAO governance for protocol upgrades

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Write tests for new features
- Follow Solidity style guide
- Update documentation
- Keep gas costs optimized

---

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

---

## 🔗 Links

- **Website**: [continuum.xyz](https://continuum.xyz) *(coming soon)*
- **Documentation**: [docs.continuum.xyz](https://docs.continuum.xyz)
- **Twitter**: [@ContinuumPay](https://twitter.com/ContinuumPay)
- **Discord**: [Join Community](https://discord.gg/continuum)

---

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/continuum/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/continuum/discussions)
- **Email**: hello@continuum.xyz

---

## 🙏 Acknowledgments

- [Foundry](https://book.getfoundry.sh/) - Blazing fast Ethereum development
- [Base](https://base.org) - Low-cost L2 for accessible DeFi
- [OpenZeppelin](https://www.openzeppelin.com/) - Secure smart contract libraries
- Inspired by [Sablier](https://sablier.com/) and continuous streaming concepts

---

<p align="center">
  <strong>Built with ⚡ on Base</strong>
</p>

<p align="center">
  <a href="https://base.org">
    <img src="https://avatars.githubusercontent.com/u/108554348?s=200&v=4" width="60" alt="Base"/>
  </a>
</p>
