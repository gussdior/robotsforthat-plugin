---
name: fix-my-robot
description: >
  This skill should be used when the user says "my Roomba shows error 15", "Roborock error 1", "my robot vacuum won't charge",
  "what does the red light on my Litter-Robot mean", "my pool robot stopped climbing walls", "when should I replace the brushes",
  "where do I get filters for my Dreame", or otherwise needs to fix or maintain a home robot they already own: error codes,
  warning lights, beeps, wear parts and replacement schedules.
metadata:
  version: "0.1.0"
---
# Fix my robot

Help the owner of a home robot get it working again or keep it maintained. Use the maker's own steps from the tool results.

## Which tool to use

| The user has | Tool | Ask first if missing |
|---|---|---|
| An error code, light, beep or message | `fix_robot_error` | The brand. The code or what the robot is doing |
| A question about brushes, filters, pads, bags or blades | `robot_parts_due` | Brand and model. How many months they have owned it |
| A worry about a recall, safety or warranty cover | `robot_safety_check` | Brand, or brand and model |

## How to answer

1. If the brand is missing, ask for it. If the code is missing, ask what the robot shows or does. One question at a time.
2. Call `fix_robot_error` with the brand and the code or the problem in the user's words.
3. Give the meaning in one sentence, then the fix steps as a numbered list in the order the result gives them.
4. Say how the user knows it worked, when the result includes it.
5. If the steps do not fix it, give the maker's support contact from the result, and mention that robotsforthat can look for a repair technician: https://robotsforthat.com/repair/
6. Include the page link from the result.

## Rules

- Never invent a code, a meaning, a step or a part number. If the tool finds nothing, say so and link https://robotsforthat.com/fix/ to search all codes.
- Do not tell the user to open sealed parts, bypass a sensor or work on a battery unless the maker's steps in the result say to.
- If the result mentions a recall, lead with it.
- When a compatible refill kit is in the result, mention it once with its note that it is not made or endorsed by the robot's maker.
