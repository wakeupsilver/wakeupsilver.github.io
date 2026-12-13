# Chexagon pop-ups: the two Shortcuts

A web app can't pop itself up on iPad/iPhone, so Chexagon hands a lookup table
to two Shortcuts. Add Chexagon to the Home Screen with "Open as Web App" OFF,
so pop-ups (which open in Safari) and the app share one list.

## The table Chexagon sends

Whenever a list is finished, a setting is saved, or Test is tapped, Chexagon runs
`shortcuts://x-callback-url/run-shortcut?name=Homework%20Done&input=text&text=JSON`.

JSON keys:
- `yyyyMMdd-H` (e.g. `20261214-15`): one hour of one day
- `H` (e.g. `15`): that hour on any day (manual mode only)
Values: `q` = no pop-up; a number = minimum minutes since the last pop-up (0 = every time).
No matching key = pop up every time (day one, or after a missed day in Automatic).

Automatic: before the start hour `q`; first 2 hours 720 (once); next 2 hours 20 (often);
after that 0 (every time). Finished day = all `q`. Days off between now and the next
school day = all `q`.
Manual: 1/day = 1200; 3/day = 60 in three hours (start, +2, +4); 10/day = 30 for five
hours; constant = 0; none = `q`. All `q` before the start hour.

## 1. "Homework Done"

Save File: Shortcut Input -> Shortcuts folder, Ask Where to Save off,
Subpath `chexagon-plan.txt`, Overwrite If File Exists on.

## 2. "Homework Check"

1. Text: Current Date, Custom format `EEE`. If Text begins with `S`: Stop This Shortcut.
2. Get File from Folder: Shortcuts, `chexagon-plan.txt`, Error If Not Found off.
   Get Dictionary from Input (File).
3. Text: Current Date, Custom format `yyyyMMdd-H`.
   Get Dictionary Value: Value for Text in Dictionary. Set Variable `Gap`.
4. If Gap does not have any value:
     Text: Current Date, Custom `H`; Get Dictionary Value for it; Set Variable `Gap`.
   End If
5. If Gap does not have any value: Text `0`; Set Variable `Gap`. End If
6. If Gap is `q`: Stop This Shortcut. End If
7. Get File from Folder: Shortcuts, `last-pop.txt`, Error off.
   If File has any value:
     Get Time Between Dates: File and Current Date, in Minutes.
     If Time Between Dates is less than Gap: Stop This Shortcut. End If
   End If
8. Text: Current Date, format ISO 8601. Save File: Text -> Shortcuts, Subpath
   `last-pop.txt`, Ask off, Overwrite on.
9. Open URLs: https://wakeupsilver.github.io/chexagon/?popup=1

## 3. Automations (Shortcuts > Automation), each Run Immediately -> Homework Check

- App Is Opened: games and streaming apps (not YouTube or Khan Academy).
  iOS has no "unlocked" trigger, so app opens stand in for unlocks.
- Time of Day, weekly Mon-Fri: a few times from the start hour to bedtime.
