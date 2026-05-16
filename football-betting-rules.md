# Football Betting Rules

## Goal

- Focus only on football matches.
- Prefer low-risk, positive-EV opportunities.
- Maximum 1 bet per day.
- Only bet when there is a clear signal; no forced bets.
- Treat long-term discipline as more important than short-term recovery.

## Bankroll Rules

- Use a separate bankroll from living expenses.
- Default staking method: fixed percentage of bankroll.
- Standard stake size: 1% to 2% of bankroll per bet.
- Do not increase stake because the previous bet lost.
- Do not increase stake because the previous bet won.
- No Martingale or doubling progression.
- No chasing losses.
- No parlays as a main strategy.

## Match Selection Rules

- Final output should recommend only 1 match and 1 market when asked for the safest play.
- If no match meets the standard, say "no bet" instead of forcing a pick.
- Prefer markets with some protection such as:
  - Draw No Bet / Asian Handicap 0
  - -0.25 / +0.25
  - Under 3 instead of Under 2.5 when the line is close
- Be cautious with deep handicaps that require a strong team to win by 2 or more.

## Market Analysis Rules

- Always check all three core market views together:
  - 1X2
  - Asian handicap
  - Total goals
- Do not call a play "safe" if only one market supports it.
- A slight favorite is not the same as a strong favorite.
- Low odds do not automatically mean low risk.
- If the market is split or unclear, downgrade the recommendation.

## Draw No Bet Rules

- Only recommend DNB / AH 0 when:
  - the team is clearly more stable than the opponent
  - draw is the main danger, not outright defeat
  - home/away performance supports the direction
- Do not label DNB as safe if the selected side is only a small market favorite.

## Total Goals Rules

- Before recommending an under, always check:
  - early-goal risk
  - table pressure / must-win motivation
  - whether one side can open the game alone
- A low-priced under is not automatically a strong play.
- If the game can become stretched after one goal, downgrade the under.

## Home/Away Weighting

- Increase the weight of:
  - away win consistency
  - away goals conceded
  - comeback ability after conceding first
  - home team intensity in similar spots
- Do not lean on an away side just because it is the bigger club.

## Narrative Control Rules

- Do not rely too heavily on stories such as:
  - "this team will rotate"
  - "this team is distracted by another competition"
  - "this team has stronger motivation"
- Narrative factors can support a pick, but cannot be the main reason unless backed by market structure and team data.

## Required Output Format

When analyzing future matches, use this structure:

1. Market consensus
2. Recommended market
3. Core reasons
4. Main failure path
5. Marathonbet-equivalent market
6. Final verdict: bet or no bet

## Review Rules

After each settled bet, review it under these categories:

- Direction was wrong
- Market choice was wrong
- Risk level was overstated
- Match state changed early and broke the logic
- Important home/away or tactical signal was undervalued
- Narrative was overweighted

## Known Mistake Cases

### Getafe vs Mallorca - Under 2.5

- Problem:
  - Under was treated as safer than it really was.
  - The low price created false comfort.
  - Match pressure and early-goal risk were underestimated.
- Lesson:
  - Low-priced unders still fail badly when the game can open up early.

### Aston Villa vs Liverpool - Liverpool (0)

- Problem:
  - A slight away edge was treated like a low-risk play.
  - Liverpool away instability was undervalued.
  - Aston Villa home strength and tactical readiness were underestimated.
  - Rotation/distraction narrative was overweighted.
- Lesson:
  - DNB is not automatically safe when the selected side is only marginally stronger.

## Default Instruction Template

Use this when asking for future match analysis:

```text
请按以下规则分析今天的比赛并最终只推荐1场最稳盘口：

1. 只推荐1场比赛+1个盘口
2. 优先低风险，不追高赔率
3. 不把轻微优势盘当稳胆
4. 小球盘必须评估早球风险和抢分动机
5. DNB/平手盘必须确认不是“输球风险大于平局风险”
6. 必须同时参考1X2、亚洲盘、大小球三类市场是否一致
7. 必须写出这单的失效路径
8. 如果没有足够稳的盘，直接告诉我“不下注更好”
9. 最终结论要区分：
   - 市场共识
   - 你的推荐
   - 马博可下对应盘口
10. 不要因为赔率低就默认更稳
```

## Maintenance Rule

- Update this file after meaningful wins, losses, or model adjustments.
- Add new failed-case reviews when a mistake reveals a repeatable pattern.
- Keep the rules practical and short enough to use every day.
