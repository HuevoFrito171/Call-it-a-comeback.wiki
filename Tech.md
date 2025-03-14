# Tech

"Call It a Comeback" (CIC) is a 10 billion token beast running on Solana—fast, cheap, and built for the community. This page breaks down the tech powering CIC, from the token mint to voting dreams. It’s raw code and real potential—check [cic_token.rs](https://github.com/huevofrito171/Call-it-a-comeback/blob/main/contracts/cic_token.rs) and join the build.

## Solana Backbone
Why Solana? It’s the engine for CIC’s hustle:  
- **Speed**: ~400ms block times—votes land instantly, winners claim fast.  
- **Cost**: ~$0.00025 per transaction—send 100 CIC for pennies.  
- **Scale**: Handles 10B CIC and thousands of votes without choking.  
CIC’s lean and mean because Solana’s built for it.

## CIC Token
- **Supply**: 10,000,000,000 CIC (10B), fixed—no inflation, no surprises.  
- **Decimals**: 9—so 1 CIC = 1.000000000, and 10B = 10,000,000,000.000000000 raw units.  
- **Type**: SPL Token, Solana’s standard—interoperable with wallets, DEXs like Raydium.  
- **Code**: Minted in [cic_token.rs](https://github.com/huevofrito171/Call-it-a-comeback/blob/main/contracts/cic_token.rs)—Rust + Anchor, deployed via Solana Playground.  
- **Authority**: Deployer (for now)—owns the mint, can transfer or burn later.

**How It’s Made**:  
- `initialize_cic_token`: Sets up the mint, dumps 10B CIC into the payer’s associated token account (ATA).  
- Next: Lock 5B in Raydium for liquidity—Phase 1, Q1 2025 ([Roadmap](Roadmap)).

## Voting (Current)
Voting’s manual now—wallet-based, simple, and live:  
- **Nominees**: Each gets a Solana wallet—send CIC to vote.  
- **Mechanics**: Every CIC sent is the prize—winner takes all, tracked on Solana Explorer.  
- **Cost**: ~$0.00025 per vote—100 CIC’s cheap, 1M CIC’s still under a buck.  
- **Leftover**: 1B Support Fund minus weekly wins splits yearly—wallet tallies, community vote ([Voting](Voting)).  

**Why Manual?**: It’s fast to start—Phase 1 proves the concept. No contract yet, just wallets and hustle.

## Voting (Future)
Phase 2 (Q3 2025) brings the smart contract—automation’s the dream:  
- **Rust + Anchor**: Build a program—nominate, vote, tally, payout.  
- **PDA**: Program-derived addresses track nominees and votes—no manual wallets.  
- **Logic**:  
  - `start_voting`: Kick off a week.  
  - `nominate`: Register a candidate.  
  - `vote`: Send CIC from Support Fund or user wallets.  
  - `end_voting`: Top CIC haul wins, auto-transfers.  
- **Leftover Split**: Yearly contract—vote on split, cap at 50%, send CIC to winners.  

**Goal**: Voting’s a machine—push a button, CIC flows, comebacks stack.

## What’s Cooking
- **Burn**: Add a function to torch unused CIC—Support Fund or Community Decision?  
- **Transfer**: Move 1B to a Support Fund wallet—multi-sig or PDA for trust.  
- **Open Source**: [cic_token.rs](https://github.com/huevofrito171/Call-it-a-comeback/blob/main/contracts/cic_token.rs) is live—fork it, tweak it, PR it.  

## Why It Works
Solana’s speed + SPL’s simplicity = CIC’s edge. 10B tokens, wallet votes, and a contract on deck—tech’s the muscle behind the mission. Got a better stack? Code it—[Get Involved](Get-Involved) or [Issues](https://github.com/huevofrito171/Call-it-a-comeback/issues).

Let’s make 10B CIC a tech legend—start manual, end unstoppable.