# Environment Variables

All frontend env vars must be prefixed with `VITE_` to be exposed to the client bundle.

| Variable | Required | Default | Description |
|:---------|:---------|:--------|:------------|
| VITE_API_URL | Yes | — | Backend API base URL |
| VITE_HORIZON_URL | No | testnet | Stellar Horizon endpoint |
| VITE_SOROBAN_RPC_URL | No | testnet | Soroban RPC endpoint |
| VITE_NETWORK_PASSPHRASE | No | Test SDF Network | Network passphrase |
| VITE_CONTRACT_STELLAR_SEND | Yes | — | StellarSend contract address |
| VITE_CONTRACT_ESCROW | Yes | — | Escrow contract address |
| VITE_CONTRACT_FEE_COLLECTOR | No | — | Fee collector contract address |

## Setup

Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

Never commit `.env` — it is in `.gitignore`.
