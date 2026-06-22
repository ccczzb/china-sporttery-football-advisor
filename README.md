# China Sporttery Football Advisor

A Codex skill for China Sporttery football betting analysis. It maps football match research into China Sporttery-style markets such as 胜平负, 让球胜平负, 比分, 总进球, 半全场, 单关, 串关, and 混合过关.

The workflow combines:

- China Sporttery fixed odds and available markets
- Overseas bookmaker odds and market movement
- Recent team form and tactical matchup
- Abnormal-result diagnosis: whether a weak team holding a favorite came from real strength, favorite control scoring, poor form, tactical mismatch, or variance
- Injuries, suspensions, likely lineups, player condition, and rotation risk
- Weather, venue, travel, rest, motivation, and off-field factors
- Group standings, qualification incentives, potential knockout opponents, and 控分/挑对手 risk
- Cross-group weak-vs-strong patterns, so favorites below very low odds are not blindly used as "safe" parlay anchors

## Install

Copy this folder into your Codex skills directory:

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\china-sporttery-football-advisor"
```

Restart Codex after installation so the skill is discovered.

## Usage

Ask Codex something like:

```text
用 china-sporttery-football-advisor 分析今天西班牙沙特、乌拉圭佛得角、伊朗比利时、新西兰埃及该怎么买，本金30，输出稳健票、均衡票、博高赔票、比分小注和资金分配。
```

The skill is designed for decision support and risk management, not guaranteed profit. Always verify final ticket-machine odds and local lottery rules before buying.
