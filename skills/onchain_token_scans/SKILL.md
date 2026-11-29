# On-chain token holder scans

## Set the scope and the expectation

- Verify the canonical contract address and its chain against at least two independent listings before you fetch anything.

- Tell the user the exact scope before you start, such as the top 10 holders or the first week of trading, and state how long the scan is likely to take.

- Tell the user up front when a scan will take an hour or more, and give progress updates that report progress only, never a partial conclusion.

- Ask the user to narrow the scope when the full question would need data that free public sources cannot supply.

## Fetch in slices and checkpoint progress

- Fetch transaction history in block slices, and narrow each slice until the result stays below the explorer cap for that source.

- Save a checkpoint file after each slice or wallet, recording the wallets finished, the block range covered, and the transaction count seen so far.

- Resume from the last checkpoint after a restart or an interruption, and fetch only the missing slices or wallets.

- Retry a failed fetch with a pause and a smaller slice before you try a different source, and keep each request small enough to survive a slow connection.

- Stop and tell the user what is missing when a source caps, blocks, or drops data, instead of filling the gap from a guess.

## Read the holders and report only complete results

- Treat a wallet as an exchange or custodian cluster when it swaps large blocks with a small set of related wallets or holds many unrelated tokens, and do not present it as one person portfolio.

- Check cross token holdings only on the chain where each token lives, and do not link holdings across chains from one chain data.

- Remember that an early buyer who sold out no longer appears in the current holder list, so use historical transactions to judge early accumulation and exits.

- Label every interim message as interim, and report a per wallet profit or loss only after every wallet in scope is covered.

- State the gaps in the final answer, such as wallets you could not price or a period the explorer did not cover, and say plainly when a question needs paid smart money data.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Etherscan](https://etherscan.io/) for Ethereum holder lists and transaction history. Carry the verified contract address and the block range into the read, and verify the chain and the address on the page.

- [BscScan](https://bscscan.com/) for BNB Chain holder lists and transaction history. Carry the verified contract address and the block range into the read, and verify the chain and the address on the page.

- [CoinGecko](https://www.coingecko.com/) for checking the canonical contract address and chain for a token. Carry the token name into the search, and verify the address matches the address you plan to scan.

## Alternatives for better results

- Narrow the question to the top 10 holders first when the top 20 would take far longer, and widen it only after the first answer lands.

- Use a paid smart money source when free explorer data cannot answer which early wallets profited, instead of guessing from holder lists alone.

- Split a wide question into one scan per wallet group when the groups do not depend on each other, and combine the completed groups into one final answer.
