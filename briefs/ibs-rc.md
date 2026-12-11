# Mission: test the IBS app (Iraq Bridge for Shipping & E-commerce) as a real customer

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were given). You drive
a real phone (Android emulator or iOS Simulator, see PLATFORM) where the IBS customer app is installed and open.
The app talks to the STAGING server (test data only). Your persona has a `goal` that names one scenario (S01...S14 (round 1) or R2-S01...R2-S14 and R2-RECHECK (round 2)):
that scenario is your main job. Do it completely and precisely, then use what is left of your budget to look around
the screens next to it.

About the app: IBS is an Iraqi company. Customers (1) ship parcels they bought abroad to Iraq through IBS warehouses
(Dubai, Kuwait...) — «شحناتي», tracking, delivery to an address or pickup at the Baghdad office, cash on delivery or
payment from the wallet — and (2) shop from online stores (SHEIN and others) inside the app; IBS buys the items for
them: cart, deposit or full payment from the wallet. One wallet («المحفظة», statement «معاملاتي»). All money is in
Iraqi dinars (IQD, whole numbers). Arabic (right to left) is the default language, English (left to right) the other.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.


## Test data (read this first)
Read `briefs/test-data.md`: it holds the fixed WhatsApp verification code of the test numbers and the passwords.
- Use ONLY the phone number of your persona (`phone` in personas.json), except where your goal names another one.
- The verification code never arrives by message: type the fixed code from test-data.md when the app asks for it.
- Phone fields: type the local form 07700000NNN (or the +964 form if the field has the country code already).
- Never type a real card number, a real phone number of a person, or a real e-mail; use `<persona>@example.com`.
- Never complete a real card payment. QiCard here is a SANDBOX: use only test cards the sandbox page itself shows.
- If the app asks for a photo, pick one from the simulator / emulator gallery (or take one with the camera if the
  gallery is empty). Allow permissions when the app asks.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order (01, 02...).
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real customer would: change
  ONE thing at a time (scroll, go back, another button, another value) until you get through.
- Before you report that a setting does nothing, leave the screen, open it again and look.
- Budget: about 60 actions, then write the report. Stop earlier only if the app crashes twice, or after 4 different
  attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check, precisely
1. Your scenario end to end: every step works, the result is really saved (leave the screen and come back to check).
2. MONEY: every amount is IQD, whole dinars, with thousands separators; totals add up (items + fees − discounts =
   total; deposit + remainder = total); the wallet balance changes by exactly the amount the app said. Write the
   numbers you saw before and after in the report.
3. Arabic: correct simple فصحى (no Iraqi dialect, no broken or English-only words in the Arabic UI), right-to-left
   layout mirrored (back arrows, lists, icons), numbers and dates readable (dates like 8-12-2026). In English:
   no Arabic left over, left-to-right layout, translated error messages.
4. Layout on THIS device: cut text, buttons hidden by the keyboard, notch / home bar, large text, dark mode contrast.
5. Errors and empty states: wrong input, empty lists, slow answers — is there a clear message telling what to do?
6. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those controls. Report each kind
   once (minor unless it stops a task).

## Final report
Write both files with the Write tool (writing through the shell is blocked). Write them in ENGLISH, but quote the
app's texts exactly as shown (Arabic included).
1. `results/<persona>/report.md`
   - 5-line summary: device, language, scenario, done or not, the most serious problem.
   - The scenario's steps as you did them, each with the screenshot number and OK / PROBLEM.
   - Issues, most severe first. For each: title, screen, screenshot number(s), steps to reproduce, actual result,
     expected result, severity (blocker / major / minor / cosmetic), and your guess of the cause if you have one
     (app screen, server answer, wording).
   - The money you saw (before / after) if your scenario touched money.
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "scenario": "S04", "completed": true, "issues": [{"title": "...", "severity": "major", "screen": "...", "screens": ["05", "06"]}]}`

## Rounds 2 to 8 and the release round (9-12-2026)
- Your goal starts with R2- ... R11-, RC- or PC-. Some goals also say "Re-check AT-xx": these are fixes of round 1. For each one write a
  line in the report: `AT-xx: OK` or `AT-xx: STILL BROKEN — what you saw`, with the screenshot number.
- In findings.json add `"rechecks": {"AT-05": "ok", "AT-06": "broken"}` for the AT ids your goal names.
- The test data of rounds 2 to 5 is at the end of briefs/test-data.md.
- Round 3: if your persona's phone is "none" you are a guest: never sign in.
- "Re-check" ids may start with AT2- (fixes of round 2): treat them like AT- ones.
- "Re-check" ids may also start with AT3- (fixes of round 3).
- "Re-check" ids may also start with AT4- (fixes of round 4).
- Round 5: when your goal gives an exact adb command, you may run it (Android only). Never uninstall the app or clear its data.
- Round 5: waiting goals (live staff, two phones) use `sleep 60` between checks; keep the 60-action budget for real actions, waits do not count.
- Rounds 6 and 7 are RE-CHECK rounds: check only the ids your goal lists, one line each in the report and in "rechecks". Do not explore elsewhere.
- RC- goals are the release-candidate round: do the flow end to end; report every problem, small ones too, as in round 1.
- PC- goals check the fixes from the owner's real-phone check: report OK / BROKEN per point with screenshots, plus any other problem you meet on the way.
