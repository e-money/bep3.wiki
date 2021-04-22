A braindump of testing ideas and tooling enhancements subject to revision.

### Trx edge cases:

#### Non-overlapping expiration exploits
Due to chain, deputy timing discrepancies, front-running potential, and processing delays:
Claim the near-expired transaction, and refund it at the opposite end.

#### Reentrancy
Identify any circumstances to process a swap transaction more than once at each chain. Please note, once a Swap transaction is processed, it generates a chain event which the Deputy reads and sends to the next chain-hop. 

#### Halting / Resuming the deputy
Examine temporal/qualitative side-effects upon Deputy operational resumption for incomplete single-chain swap trx (HTLT, Claim, Refund).

#### Replay swaps
Replay concurrently with Deputy and post Deputy processing at any stage.

#### Concurrency
Stress testing above scenarios etc... 
*Side note, Deputy is not employing concurrency for processing swaps other than tracking the chains block activity.*

#### Crashing deputy
Trx_log Eth transaction hash uniqueness violations have been observed under artificial debugging scenarios.

### Illicit platforms composable economic gain:

Examine Uniswap token pricing swings with open swap profit-earning potential.

### Alerts

Trigger Report for high balance relays, token value, circulation swings.

Velocity alerts--not only spikes but frequent repeat activity.

Correlate Deputy swap activity with chain Defi activity, Avalanche, Uniswap, Dex, etc.

### Tooling to enhance operations and validate test scenarios

Single E2E transaction tracing responding to customer inquiries.

Submit full or partial swap (HTLT, Claim, Refund) transactions at either direction with test networks baked-in. Optionally bypassing deputy.

Display balance and fund relay post-effects for single executed swaps (E-money &lt;-&gt; Eth) Stakeholders 
(Chains' 2 deputies, swap contract approval balance, token balance, e-Money supply balances, user(s).

Aggregate effects for x concurrent swap operations by time, by trx ids, address.