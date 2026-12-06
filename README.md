# Hardhat Smart Contract Lottery

A decentralized raffle written in Solidity 0.8 and built with Hardhat. Players pay an entrance fee in ETH, and a Chainlink-powered process picks a random winner on a fixed interval.

## How it works

`contracts/Raffle.sol` combines two Chainlink services:

- **Keepers (Automation):** `checkUpkeep` returns true when the raffle is open, the interval has passed, there is at least one player, and the contract holds ETH. `performUpkeep` then closes the raffle and requests random numbers.
- **VRF v2:** `fulfillRandomWords` receives the random number, picks the winner, pays out the balance, resets the players array and reopens the raffle.

Other details:

- Custom errors instead of revert strings: `Raffle__NotEnoughEthEntered`, `Raffle__TransferFailed`, `Raffle__NotOpen`, `Raffle__UpKeepNotNeeded`.
- Events: `RaffleEnter`, `RequestedRaffleWinner`, `WinnerPicked`.
- A `VRFCoordinatorV2Mock` is included so the whole flow runs on a local Hardhat network.

## Tests

`test/unit/raffle.test.js` covers the constructor, entering the raffle (revert on low payment, player recorded, event emitted, blocked while calculating), `checkUpkeep` (no ETH, raffle not open, interval not passed, all conditions met) and `fulfillRandomWords` (only after `performUpkeep`, picks a winner, resets state and pays out).

```bash
yarn install
yarn test
```

## Configuration

Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.

| Variable | Used for |
| --- | --- |
| `RINKEBY_RPC_URL` | RPC endpoint for the testnet |
| `RINKEBY_PRIVATE_KEY` | Deployer key. Use a throwaway test key only |
| `ETHERSCAN_API_KEY` | Contract verification |
| `COINMARKETCAP_API_KEY` | Gas reporter |

Note: Rinkeby has been shut down. To run the staging flow, point `hardhat.config.js` and `helper-hardhat-config.js` at a current testnet and use that network's Chainlink VRF coordinator and gas lane values.

## Tested with

Node 18 and the pinned versions in `package.json` (Hardhat 2.9.9, hardhat-deploy 0.11.10, Chainlink contracts 0.4.1). Newer Chainlink mocks require registering the consumer, which these tests predate.
