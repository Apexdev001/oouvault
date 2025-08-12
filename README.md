# OOUVault

OOUVault is a secure ERC-20 token vault deployed on the Base Sepolia testnet.  
This project consists of:  
- A Solidity smart contract that securely stores a single ERC-20 token (OOUToken)  
- A Next.js frontend app with wallet connection, allowing users to deposit and withdraw tokens  

---

## Project Structure

- `contracts/OOUVault.sol`: Solidity vault contract (deployed on Base Sepolia)  
- `oouvault-frontend/`: Next.js + Tailwind + RainbowKit frontend app  
- `README.md`: This file  

---

## Getting Started

### 1. Run the Frontend Locally

```bash
cd oouvault-frontend
npm install
npm run dev
