> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://raw.githubusercontent.com/alexandr-kazakov/public_images/main/solana-crendel-bot-readme-logo.jpg" width="200" alt="Solana Crendel Bot Logo" /></a>
</p>

  <p align="center">A progressive Node.js API for a Solana trading bot that automates trading on the Raydium exchange.</p>

  [![Support me on Patreon](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Fshieldsio-patreon.vercel.app%2Fapi%3Fusername%3Dalexkazakov%26type%3Dpatrons&style=flat)](https://patreon.com/alexkazakov)


## Description

The Solana Crendel Bot API is built with NestJS, TypeScript, and Node.js. The trading bot tracks new token pools on Raydium, buys tokens, and sells them.

## Features

- Token checks: freezeAuthority, mintAuthority, is not initialized, etc.
- Advanced token selling: additional attempts to sell when an error occurs.
- Rich logs in the console.
- Option: LP burned check.
- Option: selling timeout.

## Requirements

- Nodejs v.21.x

## Installation

```bash
$ npm install
```

## Running the app

```bash
# development
$ npm run start

# watch mode
$ npm run start:dev

# production mode
$ npm run start:prod
```

## Test

```bash
# unit tests
$ npm run test

# e2e tests
$ npm run test:e2e

# test coverage
$ npm run test:cov
```

## How to use

- Create and set up the config (the .env file) in the project root.
- Run the app with the `npm run start` command.
- Use the endpoints to control the bot by sending any POST requests to:
	1. http://localhost:3000/api/monitor/start to start.
	2. http://localhost:3000/api/monitor/stop to stop (all current tokens will be processed; new tokens will no longer be monitored).
- Check the logs in the console.

## Config setup

See .env.example
Create a .env file in the project root next to env.example and copy the config from .env.example into it.
```
MAX_LAMPORTS = max transaction fee for each TX(150000 ~= 0.000155 SOL)
MAX_RETRIES = max retries to send a new token
TOKEN_AA_ADDRESS = Solana address by default is "So11111111111111111111111111111111111111112", do not touch it
TOKEN_AA_DECIMALS = Solana decimals by default is "9", do not touch it
TOKEN_AA_AMOUNT = the SOL amount for which new tokens should be purchased
TX_DIRECTION = transaction direction by default is "in", do not touch it
SELLING_TIMEOUT = time to sell a new token(1000 = 1sec)
IS_BURNED_CHECK = use LP burned check for new tokens

SOLANA_RPC_URL = https://mainnet.helius-rpc.com/?api-key=YOUR_API_KEY
SOLANA_WS_URL = wss://mainnet.helius-rpc.com/?api-key=YOUR_API_KEY
PAYER_WALLET_PRIVATE_KEY = Your Solana wallet private key like: "wG7LPvk...Z6gSEeZ". Tokens will be bought/sold from this wallet, also paid fee.

APP_PORT = port on which the application will run
```

## Tips and tricks
- Don't use free RPC nodes.
- Try increasing the fees (MAX_LAMPORTS) to improve prioritization of your transactions.
- When setting a token-sale timeout, keep in mind that sending and confirming the transaction will also take time.

## Support

Solana Crendel Bot is an MIT-licensed open-source project. You can say thanks here:

[![Support me on Patreon](https://img.shields.io/badge/Patreon%20-be%20a%20
- Author - [Alexandr Kazakov](mailto:alexandr.kazakov1@gmail.com)

## License

Solana Crendel Bot  is [MIT licensed](https://github.com/alexandr-kazakov/solana-crendel-bot/blob/main/LICENSE).


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
