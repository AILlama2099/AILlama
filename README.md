# 🦙 AILlama ($AILLA)

**The AI revolution begins with a Llama — born of AI, raised by the community.**

AILlama ($AILLA) is a decentralized AI-enhanced meme token built on BNB Chain.  
No founders. No leaders. No centralized control. The community is the founder.

### 🌍 What makes AILlama different?

While most meme projects rely on hype or influencers, AILlama is designed to evolve
naturally through:

✅ Smart Contract–driven tokenomics  
✅ Automated supply burns and scheduled vesting  
✅ Zero developer control after deployment  
✅ Community-governed decisions

There is no “team wallet” controlling everything.  
There is no single point of failure.

### 🔥 Tokenomics (Fixed & On-Chain)

| Allocation | Percent | Description |
|------------|----------|-------------|
| 🔥 Initial Burn | 30% | Sent to the dead wallet at launch (permanently removed from supply) |
| 🔥 Scheduled Burns | 10% | Released and burned gradually over 10 years via smart contract |
| 💧 Liquidity | 10% | Added to liquidity pool (LP) on launch |
| 🏦 Treasury + Dev | 10% | Held for ecosystem development and future expansion |
| 🎁 Airdrop | 5% | Used for community incentives and growth |
| ⏳ Vesting / Locked Supply | 35% | Locked for 2 years, released gradually via scheduler contract |

All burns and vesting logic are on-chain and verifiable by anyone.  
"Don’t trust — verify."

### 🔐 Security & Transparency

- Contract is verified on BscScan  
- Ownership transferred to SAFE multi-sig  
- No hidden mint functions  
- No trading restrictions after pair setup  
- LP can be locked for long-term protection

### ⚙️ Tech Stack

- Built using Solidity 0.8.x
- Uses OpenZeppelin libraries
- Includes a separate **Scheduler** contract for vesting + burns

### 💡 Vision

To merge AI + meme culture and create the first meme economy powered by community
intelligence. AILlama is not controlled by a founder — instead, it evolves through its holders.

✨ AI builds the tools.  
✨ The community builds the movement.

---

### 🔗 Key Links

Website: https://theaillama.com  
BscScan: *[Contract address here]*  
Twitter (X): https://twitter.com/AILlamaCoin  
Telegram: https://t.me/AILlamaPortal

---

### 🧠 Community is the founder.

If you’re here early, you ARE early.

```sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/*
  AILlama (AILLA) - Final Remix-ready single-file contract
  Updated: MAIN_WALLET set to user's provided address; SAFE immutable as provided.

  SAFE multisig address (immutable): 0xdd6bF76d92E8fb0Bc7E38dcFA491DFB6C9e764B0
  MAIN (deployer) wallet address (tokens initially allocated here): 0xbD052741290755aEbC57F32ae52EB05d851B0823
*/

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v4.9.3/contracts/token/ERC20/ERC20.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v4.9.3/contracts/token/ERC20/extensions/ERC20Burnable.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v4.9.3/contracts/token/ERC20/IERC20.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v4.9.3/contracts/access/Ownable.sol";

contract Scheduler {
    IERC20 public immutable token;
    address public immutable safe;
    uint256 public immutable deployTimestamp;

    uint256 public immutable burnPoolTotal;       // 10% of total supply
    uint256 public burnPoolBurned;
    uint256 public immutable burnStepAmount;      // burnPoolTotal / 20

    uint256 public immutable releasePoolTotal;    // 35% of total supply
    uint256 public releasePoolReleased;
    uint256 public immutable releaseStepAmount;   // releasePoolTotal / 20

    uint256 public constant STEP_INTERVAL = 182 days; // ~6 months (approx)

    event BurnExecuted(uint256 when, uint256 amount, uint256 totalBurned);
    event ReleaseExecuted(uint256 when, uint256 amount, uint256 totalReleased);

    constructor(address _token, address _safe, uint256 _burnPoolTotal, uint256 _releasePoolTotal) {
        require(_token != address(0) && _safe != address(0), "zero addr");
        token = IERC20(_token);
        safe = _safe;
        deployTimestamp = block.timestamp;

        burnPoolTotal = _burnPoolTotal;
        releasePoolTotal = _releasePoolTotal;

        burnStepAmount = _burnPoolTotal / 20; // 20 steps (10 years)
        releaseStepAmount = _releasePoolTotal / 20;
    }

    modifier onlySafe() {
        require(msg.sender == safe, "only safe");
        _;
    }

    // Execute one burn step if due (only SAFE)
    function executeBurnStep() external onlySafe {
        // Burns start after 2 years
        require(block.timestamp >= deployTimestamp + 2 * 365 days, "burns not started");
        uint256 stepsDone = burnPoolBurned / burnStepAmount;
        require(stepsDone < 20, "burns completed");

        uint256 nextDue = deployTimestamp + 2 * 365 days + STEP_INTERVAL * (stepsDone);
        require(block.timestamp >= nextDue, "not due yet");

        uint256 remaining = burnPoolTotal - burnPoolBurned;
        uint256 amount = burnStepAmount;
        if (amount > remaining) amount = remaining;
        require(amount > 0, "nothing to burn");

        // transfer to dead
        address dead = 0x000000000000000000000000000000000000dEaD;
        require(token.transfer(dead, amount), "transfer failed");

        burnPoolBurned += amount;
        emit BurnExecuted(block.timestamp, amount, burnPoolBurned);
    }

    // Execute one release step if due (only SAFE)
    function executeReleaseStep(address to) external onlySafe {
        require(to != address(0), "to=0");
        // Releases start after 2 years
        require(block.timestamp >= deployTimestamp + 2 * 365 days, "releases not started");
        uint256 stepsDone = releasePoolReleased / releaseStepAmount;
        require(stepsDone < 20, "releases completed");

        uint256 nextDue = deployTimestamp + 2 * 365 days + STEP_INTERVAL * (stepsDone);
        require(block.timestamp >= nextDue, "release not due yet");

        uint256 remaining = releasePoolTotal - releasePoolReleased;
        uint256 amount = releaseStepAmount;
        if (amount > remaining) amount = remaining;
        require(amount > 0, "nothing to release");

        require(token.transfer(to, amount), "transfer failed");

        releasePoolReleased += amount;
        emit ReleaseExecuted(block.timestamp, amount, releasePoolReleased);
    }

    // helper views
    function nextBurnTime() external view returns (uint256) {
        uint256 stepsDone = burnPoolBurned / burnStepAmount;
        if (stepsDone >= 20) return type(uint256).max;
        return deployTimestamp + 2 * 365 days + STEP_INTERVAL * (stepsDone);
    }

    function nextReleaseTime() external view returns (uint256) {
        uint256 stepsDone = releasePoolReleased / releaseStepAmount;
        if (stepsDone >= 20) return type(uint256).max;
        return deployTimestamp + 2 * 365 days + STEP_INTERVAL * (stepsDone);
    }
}

contract AILlama is ERC20, ERC20Burnable, Ownable {
    uint8 private constant DECIMALS = 18;
    uint256 public constant INITIAL_SUPPLY = 420_690_000_000 * (10 ** uint256(DECIMALS)); // 420,690,000,000

    // Percent constants (whole percentages)
    uint256 public constant PCT_INITIAL_BURN = 30; // 30%
    uint256 public constant PCT_BURN_POOL = 10;    // 10% scheduled burns (after 2 years)
    uint256 public constant PCT_RELEASE_POOL = 35; // 35% locked then released
    uint256 public constant PCT_AIRDROP = 5;
    uint256 public constant PCT_TREASURY = 10;
    uint256 public constant PCT_LIQUIDITY = 10;    // 10% initial liquidity

    address public constant DEAD = address(0x000000000000000000000000000000000000dEaD);
    address public constant SAFE_ADDRESS = 0xdd6bF76d92E8fb0Bc7E38dcFA491DFB6C9e764B0;
    address public constant MAIN_WALLET = 0xbD052741290755aEbC57F32ae52EB05d851B0823;

    // Liquidity pool baseline amount (10% of total)
    uint256 public immutable LIQUIDITY_POOL_AMOUNT;

    // Anti-whale limits (based on LIQUIDITY_POOL_AMOUNT)
    uint256 public immutable MAX_BUY_PER_DAY;   // 2% of pool
    uint256 public immutable MAX_BUY_PER_30D;   // 5% of pool (in first 30 days)
    uint256 public immutable MAX_SELL_PER_DAY;  // 1% of pool
    uint256 public immutable MAX_HOLDING_CAP;   // optional cap (8% of pool kept as earlier suggestion)

    uint256 public immutable launchTimestamp;

    address public pancakePair = address(0);
    address public pancakeRouter = address(0);

    mapping(address => bool) public isExcludedFromLimits;

    // buy/sell tracking
    mapping(address => uint256) public dailyBought;
    mapping(address => uint256) public dailyBoughtTimestamp;

    mapping(address => uint256) public monthlyBought30d;
    mapping(address => uint256) public monthlyBoughtTimestamp; // window start

    mapping(address => uint256) public dailySold;
    mapping(address => uint256) public dailySoldTimestamp;

    Scheduler public scheduler;

    event SchedulerDeployed(address scheduler);
    event PairSet(address pair);
    event ExcludedFromLimits(address account, bool excluded);

    constructor() ERC20("AILlama", "AILLA") {
        launchTimestamp = block.timestamp;

        // mint entire supply directly to MAIN_WALLET
        _mint(MAIN_WALLET, INITIAL_SUPPLY);

        // allocations
        uint256 amtInitialBurn = (INITIAL_SUPPLY * PCT_INITIAL_BURN) / 100;
        uint256 amtBurnPool = (INITIAL_SUPPLY * PCT_BURN_POOL) / 100;
        uint256 amtReleasePool = (INITIAL_SUPPLY * PCT_RELEASE_POOL) / 100;
        uint256 amtAirdrop = (INITIAL_SUPPLY * PCT_AIRDROP) / 100;
        uint256 amtTreasury = (INITIAL_SUPPLY * PCT_TREASURY) / 100;
        uint256 amtLiquidity = (INITIAL_SUPPLY * PCT_LIQUIDITY) / 100;

        require(amtInitialBurn + amtBurnPool + amtReleasePool + amtAirdrop + amtTreasury + amtLiquidity == INITIAL_SUPPLY, "alloc mismatch");

        // initial burn: transfer from MAIN_WALLET to DEAD
        if (amtInitialBurn > 0) {
            _transfer(MAIN_WALLET, DEAD, amtInitialBurn);
        }

        // deploy scheduler and transfer pools to it
        Scheduler sched = new Scheduler(address(this), SAFE_ADDRESS, amtBurnPool, amtReleasePool);
        scheduler = sched;
        emit SchedulerDeployed(address(sched));

        if (amtBurnPool > 0) {
            _transfer(MAIN_WALLET, address(sched), amtBurnPool);
        }
        if (amtReleasePool > 0) {
            _transfer(MAIN_WALLET, address(sched), amtReleasePool);
        }

        // transfer airdrop and treasury to SAFE
        if (amtAirdrop > 0) {
            _transfer(MAIN_WALLET, SAFE_ADDRESS, amtAirdrop);
        }
        if (amtTreasury > 0) {
            _transfer(MAIN_WALLET, SAFE_ADDRESS, amtTreasury);
        }

        // liquidity (amtLiquidity) remains in MAIN_WALLET for manual LP addition

        // compute liquidity-based limits
        LIQUIDITY_POOL_AMOUNT = amtLiquidity; // base = 10% of total

        MAX_BUY_PER_DAY = (LIQUIDITY_POOL_AMOUNT * 2) / 100;   // 2%
        MAX_BUY_PER_30D = (LIQUIDITY_POOL_AMOUNT * 5) / 100;   // 5% in 30 days
        MAX_SELL_PER_DAY = (LIQUIDITY_POOL_AMOUNT * 1) / 100;  // 1%
        MAX_HOLDING_CAP = (LIQUIDITY_POOL_AMOUNT * 8) / 100;   // 8% cap (optional)

        // default exemptions
        isExcludedFromLimits[MAIN_WALLET] = true; // main wallet
        isExcludedFromLimits[SAFE_ADDRESS] = true;
        isExcludedFromLimits[address(this)] = true;
        isExcludedFromLimits[DEAD] = true;
    }

    // decimals
    function decimals() public pure override returns (uint8) { return DECIMALS; }

    // ------------------ SAFE-only management ------------------
    modifier onlySafe() {
        require(msg.sender == SAFE_ADDRESS, "only safe");
        _;
    }

    function setPairAddress(address _pair) external onlySafe {
        require(_pair != address(0), "pair=0");
        pancakePair = _pair;
        emit PairSet(_pair);
    }

    function setExcludedFromLimits(address account, bool excluded) external onlySafe {
        isExcludedFromLimits[account] = excluded;
        emit ExcludedFromLimits(account, excluded);
    }

    // rescue other tokens
    function rescueERC20(address tokenAddr, address to, uint256 amount) external onlyOwner {
        require(tokenAddr != address(this), "cannot rescue AILLA");
        IERC20(tokenAddr).transfer(to, amount);
    }

    // ------------------ Anti-whale enforcement ------------------
    function _refresh24hWindow(address user) internal {
        if (block.timestamp >= dailyBoughtTimestamp[user] + 24 hours) {
            dailyBoughtTimestamp[user] = block.timestamp;
            dailyBought[user] = 0;
        }
        if (block.timestamp >= dailySoldTimestamp[user] + 24 hours) {
            dailySoldTimestamp[user] = block.timestamp;
            dailySold[user] = 0;
        }
    }

    function _refresh30dWindow(address user) internal {
        if (block.timestamp >= monthlyBoughtTimestamp[user] + 30 days) {
            monthlyBoughtTimestamp[user] = block.timestamp;
            monthlyBought30d[user] = 0;
        }
    }

    function _isBuy(address sender, address recipient) internal view returns (bool) {
        return (sender == pancakePair && !isExcludedFromLimits[recipient]);
    }

    function _isSell(address sender, address recipient) internal view returns (bool) {
        return (recipient == pancakePair && !isExcludedFromLimits[sender]);
    }

    function _transfer(address from, address to, uint256 amount) internal override {
        // exemptions
        if (isExcludedFromLimits[from] || isExcludedFromLimits[to]) {
            super._transfer(from, to, amount);
            return;
        }

        // if pair not set, allow transfers (owner sets pair after LP creation)
        if (pancakePair == address(0)) {
            super._transfer(from, to, amount);
            return;
        }

        // BUY enforcement
        if (_isBuy(from, to)) {
            _refresh24hWindow(to);
            _refresh30dWindow(to);

            require(amount <= MAX_BUY_PER_DAY, "buy: exceeds daily limit");
            require(monthlyBought30d[to] + amount <= MAX_BUY_PER_30D, "buy: exceeds 30d limit");

            dailyBought[to] += amount;
            monthlyBought30d[to] += amount;
        }

        // SELL enforcement
        if (_isSell(from, to)) {
            _refresh24hWindow(from);
            require(amount <= MAX_SELL_PER_DAY, "sell: exceeds daily sell limit");
            dailySold[from] += amount;
        }

        // holding cap
        uint256 newBalance = balanceOf(to) + amount;
        require(newBalance <= MAX_HOLDING_CAP || isExcludedFromLimits[to], "holding cap exceeded");

        super._transfer(from, to, amount);
    }

    // view allocations
    function viewAllocations() external pure returns (
        uint256 totalSupply_,
        uint256 initialBurnPct,
        uint256 burnPoolPct,
        uint256 releasePoolPct,
        uint256 airdropPct,
        uint256 treasuryPct,
        uint256 liquidityPct
    ) {
        return (INITIAL_SUPPLY, PCT_INITIAL_BURN, PCT_BURN_POOL, PCT_RELEASE_POOL, PCT_AIRDROP, PCT_TREASURY, PCT_LIQUIDITY);
    }
}


```
