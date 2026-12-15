# Genesis – Decentralized Crowdfunding DApp

A blockchain-based crowdfunding application that allows users to create fundraising campaigns, contribute ETH, and track campaign progress through a decentralized application.

## Overview

Genesis is a decentralized crowdfunding platform built using React.js and Solidity. It uses Ethereum smart contracts to manage crowdfunding activities and MetaMask to connect users' wallets.

The application also integrates CometChat to provide project-based communication.

## Features

- Create crowdfunding campaigns.
- Connect wallets using MetaMask.
- Contribute ETH to campaigns.
- View campaign details and funding progress.
- Manage campaign information.
- Smart-contract-based contribution and payout functionality.
- Refund functionality for eligible campaigns.
- Project-based group chat using CometChat.

*Note: Features should be considered implemented only to the extent they are supported by the current project code and tested successfully.*

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Tailwind CSS | User interface styling |
| Solidity | Smart contract development |
| Hardhat | Local blockchain, compilation and deployment |
| Ethers.js | Frontend and blockchain communication |
| MetaMask | Wallet connection and transaction signing |
| Node.js | JavaScript runtime |
| Yarn | Dependency management |
| CometChat | Chat integration |

## System Architecture

The frontend communicates with the Ethereum smart contract through Ethers.js and MetaMask. CometChat handles the messaging functionality separately.
<img width="866" height="1416" alt="image" src="https://github.com/user-attachments/assets/dbbb4757-c366-4ad2-a7e9-15ffc245aeb4" />


## Project Structure

```text
Genesis/
├── public/
├── scripts/
│   └── deploy.js
├── src/
│   ├── abis/
│   ├── contracts/
│   │   └── Genesis.sol
│   ├── components/
│   ├── views/
│   ├── Genesis.jsx
│   ├── CometChat.jsx
│   ├── App.jsx
│   └── index.jsx
├── hardhat.config.js
├── package.json
├── yarn.lock
└── README.md
```

## How It Works

1. A user connects their MetaMask wallet.
2. A project owner creates a crowdfunding campaign.
3. The frontend sends the campaign details to the smart contract.
4. The smart contract stores the campaign information.
5. Backers contribute ETH to campaigns.
6. The contract records contributions and updates the amount raised.
7. Eligible campaigns can proceed through the payout or refund process.
8. CometChat provides communication between project participants.

## Installation and Setup

### Prerequisites

- Node.js
- Yarn
- Git
- MetaMask browser extension

### 1. Clone the repository

```bash
git clone https://github.com/8BAMbal/Genesis-Blockchain-Crowdfunding.git
cd Genesis-Blockchain-Crowdfunding
```

### 2. Install dependencies

```bash
yarn install
```

### 3. Configure environment variables

Create a `.env` file in the root directory and add the required CometChat credentials:

```env
REACT_APP_COMET_CHAT_REGION=YOUR_REGION
REACT_APP_COMET_CHAT_APP_ID=YOUR_APP_ID
REACT_APP_COMET_CHAT_AUTH_KEY=YOUR_AUTH_KEY
```

Use your own credentials. Never commit the `.env` file.

### 4. Start the local Hardhat blockchain

Open a terminal and run:

```bash
yarn hardhat node
```

### 5. Deploy the smart contract

Open another terminal in the project directory:

```bash
yarn hardhat run scripts/deploy.js --network localhost
```

### 6. Start the frontend

```bash
yarn start
```

Open the local application URL displayed in the terminal.

### 7. Configure MetaMask

Connect MetaMask to the local Hardhat network:

- Network name: Hardhat Local
- RPC URL: http://127.0.0.1:8545
- Chain ID: 31337
- Currency symbol: ETH

Import a disposable Hardhat test account for development. Never use a real wallet's recovery phrase or private key.

## Development Network

This project can be tested using the local Hardhat blockchain. Hardhat provides test accounts with test ETH, which has no real monetary value.

Restarting the local blockchain resets its state, so the smart contract must be deployed again.

## Screenshots

Application screenshots are available in the `screenshots/` directory.

## Original Project and Attribution

This project is based on the Genesis crowdfunding application originally developed by Daltonic.

Original repository: https://github.com/Daltonic/genesis

Original tutorial: https://dev.to/daltonic/how-to-build-an-awesome-web3-crowd-funding-platform-with-react-solidity-and-cometchat-13fg

This repository is maintained by 8BAMbal and documents the local setup and any modifications made to the original project.

Please refer to the original repository's licensing terms and obtain permission where required.

## Disclaimer

This is an academic and development project. It uses a local blockchain and test ETH for demonstration. It is not intended for handling real funds.

## Credits and Acknowledgements

The original Genesis project was developed by **Daltonic**.

- Original GitHub Repository: https://github.com/Daltonic/genesis
- Original Tutorial: https://dev.to/daltonic/how-to-build-an-awesome-web3-crowd-funding-platform-with-react-solidity-and-cometchat-13fg

This repository is based on the original Genesis project. It is maintained as an academic project, with modifications and local development work documented by the repository owner.

All original work remains credited to its respective author.
