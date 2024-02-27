We provide a shell script for troubleshooting L2. By utilizing this script, you can verify whether your L2 is functioning properly or if there are any troubles. If there are no problems, the final output will be `All checks passed. System is operational`. If any unexpected errors or issues arise, it indicates that there may be some problems.

## Getting Started
Export the environment variables as below:
```sh
# Endpoints
export L1_HTTP_URL=https://rpc.mainnet.oasys.games
export L2_HTTP_URL=https://...

# Chain ID
export L2_CHAIN_ID=XXX...

# Block time varies across versions, ranging from 1s to 7s.
# The recommended value is 2s, which we use as an example here.
export L2_BLOCK_TIME=2

# L2 State Submission Interval
# The default value is 120. Only modify this if you need to customize the value.
export OUTPUT_ORACLE_SUBMISSION_INTERVAL=120

# L2 middleware accounts
# refer to the Oasys documentation for address list:
# https://docs.oasys.games/docs/verse-developer/how-to-build-verse/optional-configs#address-list
export SEQUENCER_ADDRESS=0x00... (OP_SEQUENCER)
export PROPOSER_ADDRESS=0x00... (OP_PROPOSER)
export MESSAGE_RELAYER_ADDRESS=0x00... (OP_RELAYER)
export BATCHER_ADDRESS=0x00... (OP_BATCHER)
export OUTPUT_ORACLE_ADDRESS=0x00... (L2_OUTPUT_ORACLE)
```

Download scripts, then execute script:
[oasys-opstack-troubleshoot](https://gist.github.com/tak1827/53089adfa6797a189f6e1ec025768d7a)
```sh
sh oasys-opstack-troubleshoot
```

Please ensure the final output reads `All checks passed. System is operational`. If not, there may be an issue with your building setup. Follow the instructions provided in the output carefully.