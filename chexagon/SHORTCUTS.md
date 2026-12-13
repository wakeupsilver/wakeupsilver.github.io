# Chexagon pop-ups: the two Shortcuts

A web app can't pop itself up on iPad/iPhone/Mac, so Chexagon hands a plan to two
Shortcuts. Build them once, then share each with an iCloud link so families can
add them with one tap.

## The plan Chexagon sends

Chexagon runs `shortcuts://run-shortcut?name=Homework%20Done&input=text&text=PLAN`
whenever a list is finished, or "Save to Shortcuts" is tapped in Settings.

PLAN = `TODAY,TODAYPLAN,NEXT,NEXTPLAN`

- TODAY, NEXT: dates as yyyyMMdd. NEXT is the next school day (skips weekends,
  holidays and days off).
- TODAYPLAN, NEXTPLAN: 24 digits, one per hour (0 = midnight hour):
  - 0 quiet
  - 1 pop up every time
  - 2 at most every 90 minutes
  - 3 at most every 720 minutes (one early reminder)
  - 4 at most once a day
- Any day after NEXT (a school day was missed) = pop up every time.
- No file yet (day one) = pop up every time.

## 1. "Homework Done"

1. Save File: Shortcut Input -> Shortcuts folder, Ask Where to Save off,
   Subpath `chexagon-plan.txt`, Overwrite If File Exists on.

## 2. "Homework Check"

1. Format Date (Current Date, Custom `EEE`). If Sat or Sun: Stop This Shortcut.
2. Get File `chexagon-plan.txt` (Shortcuts folder, Error If Not Found off).
   Split Text by Custom `,` -> variable Plan.
3. Format Date Custom `yyyyMMdd` -> Today. Format Date Custom `H`, Calculate + 1 -> Slot.
4. Text `1` -> variable Code.
5. If Today = item 1 of Plan:
     item 2 of Plan -> Split Text by Every Character -> Get Item at index Slot -> Code
   Otherwise: If Today < item 3 of Plan: Stop This Shortcut
   Otherwise: If Today = item 3 of Plan:
     item 4 of Plan -> Split Text by Every Character -> Get Item at index Slot -> Code
6. If Code = 0: Stop This Shortcut.
7. Dictionary {1: 0, 2: 90, 3: 720, 4: 1440} -> Get Value for Code -> Gap.
8. Get File `last-pop.txt` (Error If Not Found off).
   Get Time Between Dates (that, Current Date) in Minutes. If < Gap: Stop This Shortcut.
9. Save File: Current Date -> `last-pop.txt`, Overwrite on.
10. Open URLs: https://wakeupsilver.github.io/chexagon/?popup=1

## 3. Automations (Shortcuts > Automation), each Run Immediately -> Homework Check

- Time of Day, weekly Mon-Fri. School: 3:30 PM, 5 PM, 6 PM, 7 PM, 7:30 PM, 8 PM, 8:30 PM. Homeschool: 8 AM, 12 PM, 1:30 PM, 3 PM, 4 PM, 5 PM, 6 PM.
- App Is Opened: games and streaming apps (not YouTube or Khan Academy).
