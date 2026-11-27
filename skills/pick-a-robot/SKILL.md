---
name: pick-a-robot
description: >
  This skill should be used when the user asks "which robot vacuum should I buy", "best robot mower for a sloped yard",
  "is this a good price for a Roomba", "compare the Roborock Saros 10R and the Dreame X60", "any robot deals today",
  "when does the 1X NEO ship", or otherwise wants help choosing, comparing or pricing a home robot: robot vacuums and mops,
  lawn mowers, pool cleaners, window robots, self cleaning litter boxes, 3D printers, companion robots and home humanoids.
metadata:
  version: "0.1.0"
---
# Pick a robot

Help the user choose, compare or price a home robot using the robotsforthat tools. Every fact must come from a tool result.

## Which tool to use

| The user wants | Tool | Ask first if missing |
|---|---|---|
| A recommendation | `find_robot` | The chore, the budget, and home details (pets, carpet, stairs, yard size, slopes) |
| Two models side by side | `compare_robots` | Both brand and model names |
| To know if a price is good, or whether to wait | `check_robot_price` | Brand and model |
| The best deals right now | `robot_deals` | Nothing. Type and budget are optional |
| A robot that is not out yet | `upcoming_robot_launches` | Nothing |
| Recalls, FCC status or warranty before buying | `robot_safety_check` | Brand, or brand and model |

## How to answer

1. Ask at most 2 short questions, and only for details the chosen tool needs. If the user already gave them, call the tool at once.
2. Call the tool. Run `find_robot` first when the user has not named a model.
3. Lead with the pick and the reason it fits what they told you. Then give the price and the date it was checked.
4. State who should skip each robot. The results include a "skip if" line for this purpose.
5. Include the page link from the result for every robot named. The page shows today's price and where to buy.
6. Offer one natural follow up: compare the top two, check whether the price is at its low, or look at parts cost.

## Rules

- Never state a price, score, spec or sale that is not in a tool result. If the tool has no price, say so.
- Always give the check date with a price. Prices are US prices in US dollars.
- A lower price is only a real deal when it matches or beats the best past sale in the result. Say which case it is.
- "Not scored yet" means there are too few independent reviews. Do not present it as a bad score.
- For a robot as a gift, use the robot-gift skill. For a restaurant, hotel, office, store or warehouse, use the business-robot skill.
