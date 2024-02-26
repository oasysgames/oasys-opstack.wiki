We provide a shell script for troubleshooting L2. By utilizing this script, you can verify whether your L2 is functioning properly or if there are any troubles. If there are no problems, the final output will be `All checks passed. System is operational`. If any unexpected errors or issues arise, it indicates that there may be some problems.

## Getting Started
Export the environment variables as below:
```sh
# Endpoints
export L1_HTTP_URL=https://rpc.mainnet.oasys.games
export L2_HTTP_URL=https://...

# Chain ID
export L2_CHAIN_ID=XXX...

# L2 middleware accounts
# refer to the Oasys documentation for address list:
# https://docs.oasys.games/docs/verse-developer/how-to-build-verse/optional-configs#address-list
export L1_HTTP_URL=http://127.0.0.1:8545
export L2_HTTP_URL=http://127.0.0.1:18545
export L2_CHAIN_ID=123456789
export SEQUENCER_ADDRESS=0xa914B9cA99677b5B9B4931D25Cd634aA9D10C537
export PROPOSER_ADDRESS=0xa8d4AcF8081A20d2EFb2229169bc52750Cb085D4
export MESSAGE_RELAYER_ADDRESS=0x6a9a1914b1080C0C0409565A1536B338fb1E51De
export BATCHER_ADDRESS=0xEd98afe5ED8424A251DD0b7813f67DB2833531eF
export OUTPUT_ORACLE_ADDRESS=0x82AF673f3a3C3B54f8114d87d744E53C6be362Ee
export L2_BLOCK_TIME=2
export OUTPUT_ORACLE_SUBMISSION_INTERVAL=120
```

Download scripts, then execute script:
[oasys-opstack-troubleshoot](https://gist.github.com/tak1827/53089adfa6797a189f6e1ec025768d7a)
```sh
sh oasys-opstack-troubleshoot
```