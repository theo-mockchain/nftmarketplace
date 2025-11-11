# NFT Marketplace Demo

This repo contains a minimal Foundry project showcasing a simple `NFTMarketplace` contract.
It's designed as a quick-start example for use with [contract.dev](https://contract.dev) — link it to a Stagenet to automatically import the contract, generating a dedicated Contract Workspace with built-in analytics and tooling.

## Get Started

Follow these steps to set up this repo's NFT Marketplace with [contract.dev](https://contract.dev).

### 1. Clone this repo

Copy this repository to your local machine.

```bash
git clone <your-repo-url>
```

### 2. Create a Stagenet

Each [contract.dev](https://contract.dev) project comes with its own Stagenet — a private EVM testnet with built-in development tools.

### 3. Add Stagenet RPC URL to Foundry Project

Get your Stagenet's RPC URL from its dashboard and add it to a `.env` file in the project root:

```bash
STAGENET_RPC_URL=https://rpc.contract.dev/abc123...
PRIVATE_KEY=your_private_key_here
```

### 4. Link repo to Stagenet

Connect your Stagenet to this repo. Its `NFTMarketplace` contract will be imported and a Contract Workspace automatically generated for it.

### 5. Deploy the marketplace

Deploy `NFTMarketplace` onto your Stagenet. It will detect the new contract and activate its Contract Workspace.

```bash
source .env
forge create src/NFTMarketplace.sol:NFTMarketplace --rpc-url $STAGENET_RPC_URL --private-key $PRIVATE_KEY --broadcast
```

You can now explore the marketplace's Workspace to view its activity, asset balances, state, and more.
You can also start recording and visualizing its data — such as listed NFTs, sales volume, and function return values.
