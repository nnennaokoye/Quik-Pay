# QuikPay – Somnia Payment dApp

Create and receive QR-based payments on Somnia Shannon Testnet with gasless ERC‑20 support.

## Requirements
- Node 18+
- WalletConnect Project ID
- A funded sponsor private key for the relayer (used server-side for ERC‑20 Permit flow)

## Setup
1) Frontend env: `frontend/.env.local`
   NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=your_project_id
   RPC_URL=https://dream-rpc.somnia.network
   SPONSOR_PK=0xyour_private_key_for_sponsoring_gas

2) Contracts env: contract/.env
   PRIVATE_KEY=deployer_key_without_0x
   SOMNIA_TESTNET_RPC_URL=https://dream-rpc.somnia.network

## Run
- Web (Next.js):
  cd frontend
  npm run dev

- Contracts (Hardhat):
  cd contract
  npm run build
  npm run test

## Contract (Somnia Shannon Testnet)
- ChainId: 50312
- Explorer: https://shannon-explorer.somnia.network
- QuikPay: 0x9A2478962cC59f0A606D536937883cE5845eA400
- Tokens:
  USDC: 0x063Ac592F8cd80fa97c9D9B969C86afe611aB39B
  USDT: 0x1B2ffe2Cf88A0749D858e4e6d0307C94EA862A28
  WETH: 0x8D285c197E92645C2fE5bBe50cE6DC5580914284

## Notes
- Gasless ERC‑20 uses EIP‑2612 Permit + a server relayer at `frontend/app/api/gasless-payment/route.ts` (sponsor pays gas).
- Chainlink Automation is used to expire unpaid bills: `checkUpkeep`/`performUpkeep` are implemented in `contract/contracts/QuikPay.sol`.
- Network config and addresses: `frontend/lib/contract.ts`.

## Quick Guide 
1) Open merchant dashboard: run web app, go to `/merchant`.
2) Create request: choose token (USDC/USDT/WETH), set optional amount/description, generate QR/link.
3) Share: customer scans QR or opens the link (it encodes receiver, token, chainId, contract, and signature).
4) Pay: client builds an EIP‑2612 Permit; the server relayer calls `payDynamicERC20WithPermit` and pays the gas.
5) Confirm: view tx on Somnia Shannon explorer; merchant history auto-updates in `/merchant`.

## Troubleshooting
- Ensure `SPONSOR_PK` is set and funded on Somnia Shannon Testnet; the relayer will pay gas for ERC‑20 permit payments.
- Confirm `RPC_URL` is reachable and points to Somnia Shannon Testnet.
- Ensure `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` is set for wallet connections.
- Use Node 18+; reinstall deps if build fails.
- Chainlink Automation demo scripts: `contract/scripts/encode-upkeep-data.js`, `check-upkeep.js`, `perform-upkeep.js`.
