# YO Commit — Habit-Backed DeFi Savings

YO Commit is a consumer-first savings experience powered by the YO Protocol. Users stake funds against a personal habit, earn yield in YO vaults while the commitment runs, and redeem principal + yield on completion. If they fail, their lock period extends automatically.

## Why It Wins
- **UX Simplicity:** Create → Deposit → Complete → Redeem.
- **Creativity & Growth:** Behavioral savings + proof-of-commit, not just a vault dashboard.
- **Quality of Integration:** Real on-chain deposit/redeem flows using the YO SDK.
- **Risk & Trust:** Non-custodial UX with clear disclosures and explorer links.

## Tech Stack
- Next.js 14 + TypeScript + Tailwind
- wagmi + viem for wallet connection
- **@yo-protocol/core** for vault discovery and deposit/redeem preparation

## YO SDK Usage (Required)
YO Commit uses `@yo-protocol/core` to prepare transactions and interact with live YO vaults on Base.

Key SDK calls:
- `createYoClient({ chainId: 8453 })`
- `prepareDepositWithApproval(...)`
- `prepareRedeemWithApproval(...)`
- `getShareBalance(...)`
- `VAULTS` registry for vault address + token info

Example (from `src/components/YoCommitApp.tsx`):

```ts
const yo = createYoClient({ chainId: 8453 });

const txs = await yo.prepareDepositWithApproval({
  vault: VAULTS.yoUSD.address,
  token: VAULTS.yoUSD.underlying.address[8453],
  owner: userAddress,
  recipient: userAddress,
  amount: parseTokenAmount("25", 6),
  slippageBps: 50,
});

for (const tx of txs) {
  const hash = await walletClient.sendTransaction({
    to: tx.to,
    data: tx.data,
    value: tx.value,
  });
  await yo.waitForTransaction(hash);
}
```

## Running Locally

```bash
cd yo-commit
npm install
npm run dev
```

## Notes
- All habit data is stored in localStorage (no backend).
- Evidence uploads stay in-browser (privacy-first).
- Base is the default chain (`chainId: 8453`).
- Demo Mode can be toggled in the UI (or via `?demo=1`) to shorten habits for quick testing.
- Buddy attest is optional and uses wallet signatures locally (no backend).
- “Add Demo Habit” inserts a local-only card so you can showcase the UI without onchain txs.

## Demo Script (3 minutes)
1. Connect wallet
2. Create habit → deposit via YO
3. Show BaseScan transaction
4. Complete habit → redeem
5. Show statement view + trust panel
