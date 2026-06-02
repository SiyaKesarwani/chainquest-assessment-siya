# ChainQuest Assessment Submission

## Candidate Information

**Name:** Siya Kesarwani

**Email:** siyakesarwani1721@gmail.com

**GitHub Repository:**  
https://github.com/SiyaKesarwani/chainquest-assessment-siya

---

## Assessment Overview

This submission includes the complete implementation of the ChainQuest assessment requirements:

### Smart Contract

- Implemented `QuestEscrow.sol`
- ETH escrow workflow
- ERC20 escrow workflow
- Platform fee accounting (3%)
- Worker timeout payout mechanism
- Poster refund mechanism
- Quest cancellation and refund flow
- Fee withdrawal functionality for contract owner
- Quest lifecycle management (Open → Accepted → Submitted → Completed)

### Frontend Integration

- Implemented wallet-connected contract interaction hooks in `useQuestEscrow.ts`
- Quest creation flow
- Quest acceptance flow
- Work submission flow
- Approval and payout flow
- Timeout payout flow
- Refund flow
- Connected frontend actions to on-chain contract operations using Wagmi and Viem

All assessment requirements have been completed successfully.

---

## Test Results

The implementation was validated using the provided assessment test suite.

### Command

```bash
npm run test
```

### Result

```text
9 passing
```

### Covered Scenarios

- Scenario A: ETH quest payout with 3% platform fee
- Scenario B: Platform owner fee withdrawal
- Scenario C: Acceptance deadline enforcement
- Scenario D: Poster-only approval authorization
- Scenario E: Prevention of approval before submission
- Scenario F: ERC20-funded quest workflow
- Scenario G: Quest cancellation and poster refund
- Scenario H: Worker timeout payout claim
- Scenario I: Poster refund after review window expiration

---

## Local Deployment Addresses

### QuestEscrow

```text
0x5FbDB2315678afecb367f032d93F642f64180aa3
```

### MockUSDC

```text
0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
```

**Note:** These are local Hardhat deployment addresses generated during assessment execution.

---

## Technical Decisions

- Implemented escrow support for both ETH and ERC20 reward flows.
- Applied a platform fee model using basis points (300 BPS = 3%).
- Used OpenZeppelin's `Ownable` and `ReentrancyGuard` for access control and security.
- Implemented timeout-based settlement allowing workers to claim payment after the review window expires.
- Added poster refund functionality after review expiration.
- Followed the provided test-driven workflow and validated all assessment scenarios successfully.
- Integrated wallet-connected frontend using Wagmi and Viem for contract interactions.

---

## Screenshots

The complete workflow has been documented in the `assets/` directory.

Included screenshots:

- Wallet connected
- Quest creation
- Quest board listing
- Quest acceptance
- Work submission
- Quest completion and payout
- Worker balance after payout
- Quest board state verification

---

## Running the Project

### Install Dependencies

```bash
npm install
npm install --prefix contracts
```

### Run Tests

```bash
npm run test
```

### Start Local Hardhat Network

```bash
npm run contracts:node
```

### Deploy Contracts

```bash
npm run contracts:deploy
```

### Start Frontend

```bash
npm run dev
```

### Open Application

```text
http://localhost:3000
```

---

## Workflow Verification

The following user workflow was executed successfully through the frontend:

1. Connect wallet
2. Create quest
3. View quest on board
4. Accept quest using worker account
5. Submit deliverable
6. Approve and release payment
7. Verify worker payout
8. Verify completed quest state

All required screenshots demonstrating the workflow are included in the repository.

---

## Notes

The solution was implemented according to the provided assessment requirements and validated using the supplied automated test suite.

All nine assessment scenarios pass successfully, and the complete user workflow was verified through the frontend.

The implementation focuses on correctness, security, maintainability, and adherence to the provided specification.