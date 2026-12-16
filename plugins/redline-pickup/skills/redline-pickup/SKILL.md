---
name: redline-pickup
description: "Reads engineer or reviewer markups on drawings and turns them into a numbered pickup list. Use when the user says \"pick up these redlines\", \"list the redlines on this PDF\", \"make a list of the markups\", \"what changes are marked on this drawing\", \"turn these comments into a checklist\", \"did I pick up all the redlines\", \"compare my revised drawing to the markups\" or uploads a marked-up drawing, scan or photo."
---

# Redline pickup

Turn drawing markups into a list a drafter can work straight through, and help confirm nothing was missed. The drafter makes the changes in CAD; this skill makes sure every markup is found, understood and tracked.

## Read the markups
Go through every page. Look for anything added on top of the drawing: red, blue or green pen, clouds, strike-throughs, arrows, circled items, handwritten notes, typed PDF comments and stamps. Zoom into dense areas. Typed PDF annotations and handwriting both count.

Colour conventions differ between offices. Ask once if the user has a legend. If not, use the common one and say you assumed it: red = add or change, green or yellow highlight = correct or picked up, blue = comment or question, not a change.

## Write the pickup list
One numbered row per markup:
- **No.** running number
- **Sheet** number and title
- **Where** in plain words a person can find fast: grid lines, detail number, quadrant ("upper right, Detail 3"), or the nearest label
- **Markup** what is written or drawn, quoted exactly when it is text
- **Action** the change in drafting terms: add, delete, move, revise text to "...", change dimension from X to Y, update reference
- **Type** change, question for the engineer, or information only
- **Status** open

Rules:
- Quote handwriting exactly. If a word or number is hard to read, give your best reading followed by "(unclear)" and put the row under Questions. Never smooth over an unclear dimension, tag or value.
- One markup that affects several places (for example a tag renamed everywhere) gets one row plus a note listing the other places to check.
- A markup that changes something shown on other sheets gets a "also check" note naming those sheets.
- Do not add changes the markup does not ask for, and do not correct the engineer.

## After the list
Give the counts: total markups, changes, questions, information only, by sheet. Then "Questions to send back": the unclear rows, written so they can be pasted into one message to the engineer.

## Back-check mode
If the user gives the revised drawing as well, compare it to the list and set each row to picked up, not picked up, or cannot tell. Report anything that changed on the revised drawing that no markup asked for.

## Limits to state
Reading handwriting from a scan can miss or misread marks. Say how many pages were read and tell the user to give the list a quick pass against the original before issuing.
