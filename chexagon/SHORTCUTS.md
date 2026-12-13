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
  - 2 often: every 3rd unlock (trigger), or the next trigger once 60+ minutes have passed since the last pop-up
  - 3 at most every 720 minutes (one early reminder)
  - 4 once a day
  - 5 up to 3 a day, at least 60 minutes apart
  - 6 up to 10 a day, at least 10 minutes apart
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
7. Get File `last-pop.txt` (Error If Not Found off).
   Get Time Between Dates (that, Current Date) in Minutes -> Since.
8. If Code = 2:
     Get File `pop-count.txt` (Error off) -> Get Numbers -> Calculate + 1 -> Count
     If Count < 3:
       If Since < 60: Save File Count -> `pop-count.txt` (Overwrite on); Stop This Shortcut
   Otherwise:
     Dictionary {1: 0, 3: 720, 4: 1440, 5: 60, 6: 10} -> Get Value for Code -> Gap
     If Since < Gap: Stop This Shortcut
   Get File `pops-today.txt` (Error off) -> Split Text by `,`
     If item 1 = Today: Popped = item 2, Otherwise: Popped = 0
   Dictionary {4: 1, 5: 3, 6: 10} -> Get Value for Code -> Limit
     If Limit has any value and Popped >= Limit: Stop This Shortcut
9. Save File `0` -> `pop-count.txt`, Current Date -> `last-pop.txt`, and
   `Today,(Popped + 1)` -> `pops-today.txt` (Overwrite on).
10. Open URLs: https://wakeupsilver.github.io/chexagon/?popup=1

## 3. Automations (Shortcuts > Automation), each Run Immediately -> Homework Check

- Time of Day, weekly Mon-Fri: every hour from the start hour to 9 PM.
- App Is Opened: games and streaming apps (not YouTube or Khan Academy).
  iOS has no "unlocked" trigger, so app opens stand in for unlocks.
- For the "after an hour" rule, add hourly Time of Day automations from the
  start hour (School 3 PM, Homeschool 9 AM by default) until bedtime.
- Automatic plan: before the start hour quiet; first 2 hours once; next 2 hours
  often; after that every time. Day 1, or after a missed day: every time.
