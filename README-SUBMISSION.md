# ChainQuest Assessment Submission

## Candidate Information

**Name:** Siya Kesarwani

**Email:** siyakesarwani1721@gmail.com

**GitHub Repository:**
https://github.com/SiyaKesarwani/chainquest-assessment-siya

---

## Assessment Overview

This submission implements:

- QuestEscrow smart contract
- ETH escrow workflow
- ERC20 escrow workflow
- Fee accounting (3%)
- Timeout payout flow
- Poster refund flow
- Quest cancellation flow
- Wallet-connected frontend using wagmi
- Quest creation
- Quest acceptance
- Work submission
- Approval and payout flow

All assessment test cases pass successfully.

---

## Test Results

```bash
npm run test
```

Result:

```text
9 passing
```

- Scenario A: ETH quest payout
- Scenario B: Fee withdrawal
- Scenario C: Acceptance deadline
- Scenario D: Poster-only approval
- Scenario E: Submission required before approval
- Scenario F: ERC20 payout path
- Scenario G: Cancellation and refund
- Scenario H: Timeout payout
- Scenario I: Poster refund
```

---

## Contract Address

Local deployment address:

```text
NEXT_PUBLIC_QUEST_ESCROW_ADDRESS=0x5FbDB2315678afecb367f032d93F642f64180aa3
NEXT_PUBLIC_MOCK_USDC_ADDRESS=0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
```

---

## Screenshots

Screenshots demonstrating the complete workflow are included in the `assets/` directory:

- Wallet connected
- Quest created
- Quest accepted
- Work submitted
- Completed payout
- Worker Balance after fees deduction and Quest Board

---

## Running the Project

Install dependencies:

```bash
npm install
npm install --prefix contracts
```

Run tests:

```bash
npm run test
```

Start local blockchain:

```bash
npm run contracts:node
```

Deploy contract:

```bash
npm run contracts:deploy
```

Start frontend:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

## Notes

The implementation follows the assessment requirements and passes all provided test scenarios. The frontend is integrated with wallet actions for creating quests, accepting quests, submitting deliverables, approving payouts, claiming timeout payouts, cancelling quests, and poster refunds.