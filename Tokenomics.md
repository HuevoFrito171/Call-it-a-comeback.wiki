# Tokenomics

"Call It a Comeback" (CIC) runs on a fixed supply of **10 billion CIC tokens**, minted on Solana to power a community-driven mission. No extra minting, no inflation—just a lean, mean 10B to back the underdogs. Here’s how it breaks down, straight from [tokenomics.md](https://github.com/huevofrito171/Call-it-a-comeback/blob/main/docs/tokenomics.md).

## Total Supply
- **10,000,000,000 CIC** (10 billion)
- Built with 9 decimals on Solana’s SPL standard—1 CIC = 1.000000000, so 10B = 10,000,000,000.000000000 raw units.

## Allocation
| **Category**          | **Percentage** | **Tokens**        | **Purpose**                                                                 |
|-----------------------|----------------|-------------------|-----------------------------------------------------------------------------|
| **Liquidity Pool**    | 50%            | 5,000,000,000 CIC | Fuels trading on Raydium—locked to keep CIC flowing and valuable.          |
| **Support Fund**      | 10%            | 1,000,000,000 CIC | Goes to winners—every CIC you vote with lands in their wallet.             |
| **Community Rewards** | 15%            | 1,500,000,000 CIC | Rewards the hustle—nominating, voting, grinding—vested for loyalty.        |
| **Team**              | 15%            | 1,500,000,000 CIC | For the crew building CIC—vested over years to keep us in the fight.       |
| **Community Decision**| 10%            | 1,000,000,000 CIC | Your call—marketing, partnerships, or wild ideas, decided by vote.         |

## How It Plays Out
1. **Liquidity Pool (5B CIC)**  
   - 50% of the supply hits Raydium or a similar DEX, paired with SOL or USDC (e.g., $5K–$10K seed).  
   - Locked for 2–3 years via Team Finance or Unicrypt—nobody’s pulling the rug.  
   - Keeps CIC tradable and alive.

2. **Support Fund (1B CIC)**  
   - 10% is the war chest for winners—small businesses, charities, dreamers.  
   - Weekly votes: Every CIC you send goes straight to the winner’s wallet—no fixed prize, just what you give.  
   - End of year: Leftover CIC (e.g., 900M if 100M’s voted) splits among winners by community vote.

3. **Community Rewards (1.5B CIC)**  
   - 15% fuels the crowd—airdrops or tasks like “Nominate 5 times, get 100 CIC.”  
   - Vested over 1–2 years—keeps the grinders, not the flippers.  
   - Grows the mob that makes CIC tick.

4. **Team (1.5B CIC)**  
   - 15% for the startup crew—devs, community leads, marketing, legal.  
   - Vested (e.g., 20% yearly over 5 years)—we’re here for the long haul.  
   - Split decided post-launch by the team that builds it.

5. **Community Decision (1B CIC)**  
   - 10% is your wildcard—vote on marketing pushes, partnerships, or extra juice for the Support Fund.  
   - Could be quarterly votes via wallet tallies or a future contract.  
   - Tracked on-chain—every move’s public.

## Why 10B?
- **Scale**: Big enough for votes (100 CIC = $0.10 at $0.001) and wins (1M CIC = $1K), small enough for value to grow.  
- **Fixed**: No surprises—10B is it, coded in [cic_token.rs](https://github.com/huevofrito171/Call-it-a-comeback/blob/main/contracts/cic_token.rs).  
- **Balance**: Half for trading, a quarter for the mission, a quarter for builders and you.

## What’s Next?
- Burn unused Support Fund CIC after a decade?  
- Cap Community Rewards per wallet?  
- Community Decision voting—how often, how wild?  

Drop your take in [Issues](https://github.com/huevofrito171/Call-it-a-comeback/issues)—this is our comeback, our rules.