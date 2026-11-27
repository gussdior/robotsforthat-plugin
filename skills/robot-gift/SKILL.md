---
name: robot-gift
description: >
  This skill should be used when the user asks for "a robot gift", "a gift for my 8 year old who likes building",
  "robot toys for kids", "a coding robot for a teen", "a robot gift for my dad", "robot gifts under $100", or wants a robot,
  robot pet, robot kit or home robot as a birthday or holiday present for a child, teen, parent, grandparent, partner,
  friend or pet owner.
metadata:
  version: "0.1.0"
---
# Robot gift

Find a robot that suits the person receiving it, with today's price.

## Steps

1. Find out who the gift is for, their age if it is a child or teen, and the budget. Ask only for what is missing, in one short message.
2. Call `robot_gift_finder` with `recipient`, `age`, `budget` and `interests`. Every field is optional, so call it even with partial details.
3. Present up to 3 picks. For each: the name, the price with its check date, and who it suits.
4. If the result includes a robot kit guide (for kids, teens or anyone who likes building or coding), mention it and its link.
5. Give the gift guide link from the result.
6. If the tool asks for a closer match, pass that question on to the user.

## Rules

- Only name robots that are in the tool result. They are on sale with a price that was checked.
- If the result says nothing in that guide fits the budget, say so plainly before listing the other options.
- For children, pass the age so the kit guide matches. Do not suggest a robot the result marks for older users.
- Link to the robotsforthat page for each pick. The page shows where to buy.
