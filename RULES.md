# Gangahoria: rules and effects (stable snapshot, v130)

Read this before changing anything. Anything here that the owner has not asked to change must stay exactly as it is.

## Standing rules (from the owner, Khalid Naguib)
- Build or push only after he says "go". One change at a time, verified on his phone.
- Each update raises the version in THREE places: the page `<title>`, the header line under the month name, the login title (`Gangahoria vNN`). After raising it, check that the file contains the new number exactly 3 times and the old one 0 times.
- No voice, no speech. The in-app assistant is text only; sounds are short tones only.
- The blue (i) explanation symbol stays sparse, never on every element, and its text shows only when tapped.
- Numbers in the LMD Monthly and LMS Monthly PDFs are in blue ink.
- Never connect Gemini to the `lmd-web2` or `lmd-roster` Firebase projects. Keep its own `firebaseConfig` untouched.
- One self-contained `index.html`. No build tools.

## Business day and pay
- Business day: 8:00 am to 8:00 am next day (changed in v165, from 9:00). Use `bizNow()` (now minus 8 hours) for "today". Example: an exclusion dated today turns the person's name red only when the business day reaches that date, at 8:00 am.
- Pay period: 26th to 25th (`days()`, `pid()`).
- Status codes: D, N, DS, V, Z, C, A, S, SM, VDS (shown V/DS), R (OUT), EX (excluded).
- unit = net / 30. Open period: earned net counts from the joining day (or period start) to the last marked day. After the period ends, all days from joining count.
- Leave: 5 days per full month; late joiner earns floor(days attended / 6). Unused leave pay and extra double shifts (DS minus V/DS) = unit x 1.5. Unused leave counts only after the period ends; DS counts as it happens.
- Absence: single A = 2 units; 2-5 consecutive = 2 per day + 1; 5 A in a row = OUT from the 6th day (the app fills OUT from the 6th day on).
- S and SM are paid 100% and do not use the leave balance.
- Signed penalty forms deduct: one day = 1 unit, half day = 0.5, N days = N units.
- Compensation (500 default): only after the period ends, with no A, no signed penalty, not a late joiner.
- Counts on the dashboard are guards only. A DS counts in both D and N.

## Data
- Roster is stored sharded in Firestore (manifest `roster` plus `r-<name>-<i>` chunks). Never store it as one document.
- Backups: "Without scans" and "Scans only" parts. The LMD web / web2 backup route is the way to move ID scans.

## Technical rules that fixed real bugs
- The file starts with a stray short HTML document. Icon and meta tags go in the FIRST `<head>`; real CSS rules come after it. New CSS goes before the LAST `</style>`, and uses `!important` to beat the glass rules.
- Sheets must scroll up and down only. A sheet's `scrollWidth` must equal its `clientWidth`. Hidden checkboxes inside `.hl` buttons stay 1px wide (they once made sheets slide sideways on iPhone). Never put `min-width:0` on `.bar` children (it squashes buttons).
- Sheets (`#sh`) are solid, with the dim layer `#shd` behind them.

## Look and effects to keep
- Glass theme, light and dark. Bottom bar: Today, Roster, Reports, Roll-call, More. Payroll lives in More and in the Today card.
- The bottom bar is fully transparent (no fill, no blur, no shadow), with a thin glass rim that fades (bright on top, soft on the sides and bottom), a halo on icons and labels, and the selected pill kept.
- Selected day in the day strip: soft blue-violet tint in light mode (not dark).
- Menu text is 10% larger than the original; the ASSC form text is at its original size.
- "Roll-call" report is named LMD Daily report.

## Behaviour to keep
- Day shift Follow-up step does not exist on Friday and Saturday (business-day date). Night shift unchanged.
- Supervisor link: the Main gate is a normal post. The form (LMD form) asks "هل أنت المكلّف بالبوابة الرئيسية؟"; a yes adds the line "المشرف على البوابة الرئيسية" which the Shift report reader shows and stores (`RO.f.sg`).
- Forms: the memo is the first and default type. Memo has a "General (no employee)" mode. Exclusion memos mark the person EX and turn the name red from the exclusion date.
- Motorcycle maintenance memo (مذكرة صيانه الدراجه الناريه): a general memo with `v.bk=1`, kept under the pseudo-id `_bike` (never in an employee's records, tracker or warnings; old ones are migrated). New memos take the previous reading automatically (`v.kp` from the last approved memo, else the starting reading `RO.f.bk0`); the owner types only رقم العداد. Printed: رقم العداد, then رقم العداد في آخر صيانه · منذ آخر صيانه. ملف الدراجه الناريه lists approved ones (date, reading, distance since the previous reading), has the starting-reading box, '➕ Add an older memo' (date, optional reading, optional photos; stored approved+returned, `v.old`) and an all-in-one PDF (summary table, then each memo or its photo). Memo headers print the memo's own date, set in the memo's Date (التاريخ) field. A red warning shows under رقم العداد when the new reading is lower than the last maintenance reading.
- Deleted forms (memos and drafts) go to "Recently deleted" in Forms for 30 days (kept in `RO.f.fdel`, last 30 entries) and can be restored with their documents. After 30 days they and their documents are gone for good.
- Read ID uses the owner's own Google Gemini key. Add ID from PDF is in LMD web and LMD web2, not here.
- The assistant card only warns and suggests. It never changes data.

## Before every update
1. `node --check` every inline script.
2. Open it in the test harness at 390 x 844, light and dark; check sheets do not slide sideways.
3. Raise the version in 3 places and verify the count.
4. Branch, pull request, merge. Then tag a release if the owner calls it stable.
- Resignation memo (استقالة): approving it writes its Last working day onto the card as the resignation date (`c.rs`, linked by `c.rsm` = memo id), which turns on the blue name, مستقيل in payroll and off-the-list from the next 26th. Edit again (back to draft) or deleting that memo clears it; a date typed by hand on the card is never cleared by a memo.

- v131 (counted as a guard in the message totals from v132, so the reader compares the message count with guards + second supervisor): Shift report reader recognises the form line "مشرف ثانٍ/ name": shown under "Second supervisor", matched like the supervisor and marked D/N as a supervisor. It is not a guard in the Present list or its count, and the verification code is unchanged (the form leaves him out of it).

- v133: Guard card with a mobile number has "👤 Save to contacts": builds a vCard (name, mobile as +20..., company LMD) and opens the iPhone share / Add contact screen. Nothing else is saved; no data leaves the phone.
- v134: Save to contacts opens the contact card as a page (iPhone shows "Add to Contacts") instead of the share sheet, which only offered Save to Files.
- v135: Save to contacts also writes the job title (Guard / Supervisor / Manager) and, if the card has one, the employee code as a note.
- v135: the saved contact also has the job title (Manager / Supervisor / Guard) and a note with the employee code. v136: the contact uses the Full name from the card when one is saved.
- v137: Save to contacts rolled back to the v134 behaviour (name from roster, title and code lines removed). v135/v136 additions are not active.
- v138: Save to contacts uses the share sheet again (file always arrives) with a hint "Save to Files, then open the file and tap Add to Contacts". Contact has full name from the card, title (Manager/Supervisor/Guard), company LMD, number, note with employee code. iPhone web apps cannot add a contact in one tap.
- v139: the "Save to contacts" button was removed. Use the iPhone long-press on Call -> Add to Contacts (iPhone hides it when the number is already saved).
- v140: Planned leave. A V marked on a FUTURE business day is planned: shown pale with a dashed edge, ignored by payroll, leave balance, counts, PDFs and "last marked day" (get() returns empty for it; getA() / PLI=1 include it while marking, so the 5-V and 2-per-day limits still count it). On its day it becomes a normal V by itself. RO.f.pl remembers which V was planned; on that day the assistant card shows "Planned leave today: names. Change it if they came." (warning only).
- v141: Month grid cells are rounded squares (8px corners, thin gap around each cell); look only. Today column keeps an orange outline.
- v142: Month grid opens on today's column each time it is shown (goToday on show) and horizontal swiping snaps so a day column always rests next to the name column (scroll-snap, glide then snap; no vibration tick on iPhone web).
- v143: month grid swipe stops one day at a time (scroll-snap-stop: always). To go back to the glide, remove "scroll-snap-stop:always" (that was v142).
- v144: month grid ticks: a very short click sound (tone only, follows the app sound switch) plus a haptic tap attempt each time the swipe passes a day column. iPhone may block the haptic during scrolling; the sound works after the first touch.
- v145: tick on taps (buttons, tabs, cells, rows, toggles; not text boxes) and while the month grid or the day strip passes a day. Status marks keep their own sound (no double tick). One tick per 60 ms; the app sound switch turns it off.
- v146: iPad sound fix. The tick audio is now unlocked after a finished tap (touchend/click: resume + one silent sample) and only plays when the audio is running. iPad has no haptic motor, so the tap feel there is sound only.
- v147: Out marker. After the day a person is out (exclusion memo EX, resignation, or out by absence) the first blank cell gets a dark line on its left edge (like the month-start line). Blank cells from then on are tappable: an exclusion opens its memo (as before); a resignation or absence-out opens the guard card when no code is selected (with a code selected, marking still works). Look only; payroll, counts and PDFs unchanged.
- v148: the out marker is three thin red circles side by side in the first blank cell after the out day (replaces the v147 line). Same tap behaviour.
- v149: tick strength fixed at about 2 of 10 of v145 (gain .01). The phone volume still scales it; a web app cannot read or ignore it. Only the sound on/off switch controls it.
- v150: the out circles also show after 5 consecutive absences (the out day is the 5th A, so the first blank cell AFTER it gets them, like an exclusion).
- v151: guard card has "Copy name & rank" (full name - rank, e.g. "name - فرد") to paste into a new contact; the iPhone long-press on Call only carries the number.
- v152: employees with an exclusion (EX) are sorted to the bottom of their group with the other out people, away from active employees.
- v153: in each group the order is active employees, then resigned (by resignation date), then EX / 5-absence out people at the very bottom.
- v154: on the contact card the 'Out (5 absences)' row is fully red; its Cancel button is green.
- v155: on the contact card the 'Resigned' row is blue (the 5-absence row stays red); Cancel resignation is green.
- v156: Roll-call signatures: Manager - Night has a 'Sign as me' button that uses the day-manager signature for that date (RO.f.mn); the normal Sign button for another night manager is unchanged.
- v157: when a shift has two supervisors, the second one counts as a guard (فرد) in the ASSC and LMD daily reports: listed first among the guards (number 1), job column stays مشرف in the LMD report; the first supervisor stays alone under المشرفين.
- v158: planned rule extended: future D, N, DS, SM, VDS and CG are planned (dimmed, dashed, not counted) like V until the day arrives; A, Z, S, C, EX and OUT cannot be planned.
- v159: C (عارضة) can also be planned ahead; only A, Z, S, EX and OUT cannot.
- v160: general memos (no employee) are filed in their own 'General memos' folder (id _gen, button in the Forms sheet), titled by the start of the memo text; old general memos move there automatically.
- v161: general memos are tracked again: they show in the Forms tracker (titled by their text) and count in the Today memo/forms reminders and assistant lists.
- v162: General memo mode no longer asks for an employee; a general memo has a 'Memo name' field (a word or two for the cause) used as its title everywhere (fallback: first two words of the text).
- v163: the daily roll-call (ASSC and LMD reports) opens on the active shift: Day from 9:00 to 21:00, Night from 21:00 to 9:00; Both is still a button.
- v164: fixed the Roll-call tab not opening (v163 used a helper that the roll-call code cannot see); it now picks Day (9:00-21:00) or Night by the clock directly.
- v165: shifts start at 8:00 (was 9:00): Day 8:00 am to 8:00 pm, Night 8:00 pm to 8:00 am; the business day also starts at 8:00 (`bizNow()` now minus 8 hours). Applies to Today, Shift start, Roll-call default, assistant timing and General memos. Past saved records are unchanged.
- v166: new Today card 'Bot report' (read only): reads the Telegram bot's `bot-<date>` document, shows the supervisor, present / DS / leave counts for the active shift and lists differences from the roster. It never changes the roster; the old manual method stays. Needs the bot connected to the lmd-gemini project (PROJECT_ID).
- v167: Bot report card - "+N more" opens the full list; the first scanner (supervisor) is counted separately from Present; a guard the bot sees at night who is D in the roster is suggested as DS; each difference has Apply (one name) and there is Apply all (asks first, uses the normal roster write so Undo works); names whose card code is missing on the contact card show "not in roster" with no Apply. The bot (separate Cloudflare file) now also marks a night scan as تطبيق (DS) when the roster has D for that date.
- v168: Tamam (LMD daily) report - new button "ملء النقاط من البوت" above the points list: fills the empty insurance points of the shift from the posts the supervisors sent through the bot (never overwrites a point you set; "مخزن LMS" becomes the LMS point so those guards go to the store list; other post names are added to the point list if missing; leave/absence entries are skipped).
- v169: Tamam (LMD daily) report reads the guards' posts from the bot by itself: when the report opens it loads the bot document of that date and shows each guard's post as his point (a point set by hand always wins; nothing is written until you change a point). "مخزن LMS" becomes the LMS point (store list); "ال ام اس" and the other posts stay ordinary points. Needs the guard's card code on his contact card. The v168 button now stores the bot points as fixed ones.
- v170: Fixed the 📎 Add document button in every form editor (general memos included): two functions were both named atLoad since v89, so picking a photo threw an error. The reload of a saved form's photos is now atReload.
- v171: Bot report, Tamam points and Bot-to-roster mapping also understand guards the supervisor added by name who have no card code (the bot stores their roster id as the code).
- v172: Bot report card also checks the supervisor who is using the bot (he never scans himself): if his roster status for the shift is not that shift he shows as a difference with Apply.
- v173: In the Day view the black R badge now shows a stop sign 🛑 with the cause inside: A (5 A in a row), EX (exclusion memo), RS (resigned), or OUT when unknown. Display only; the stored code stays R.
- v174: OUT stop sign 🛑 now fills the Day view badge and also shows on every blocked day in the Month grid. The cause inside is 5A (5 A in a row) or EX (exclusion memo); the resignation cause was removed (the last day is the 25th and the name is gone next month).
- v175: Month grid back to the black blocked days with the three circles (the stop sign 🛑 stays on the Day view badge only, with 5A or EX inside).
- v176: Month grid: days before the joining day are light gray, blocked (OUT) days after the 5 A are light green (stronger than the gray); no more black squares. The Day view stop sign badge stays black.
- v177: Month grid: blocked (OUT) days after the 5 A are blue-gray instead of light green (dark mode has its own tone).
- v178: Login screen shows a quiet line 'Designed by Gangahoria' under the title.
- v179: Dark mode: blocked (OUT) days in the Month grid are almost the same gray as the before-joining days.
- v180: Dark mode: blocked (OUT) squares in the Month grid fill the cell like the before-joining squares (nearly touching). Cause: the dark background shorthand reset background-clip.
- v181: Month grid: every blocked day after the three circles (EX, OUT, resign) shows the blue-gray square (dark: same gray, nearly touching), even when no OUT cell is stored.
- v182: Bot report card: a supervisor (managers/supervisors group, including the extra supervisor) is never proposed as DS, only D or N.
- v183: Bot report card: the no-DS rule for supervisors does not apply to Khalid Naguib (he may be DS, also on consecutive days).
- v184: A memo or form that was already sent, returned or approved keeps its original date when opened and sent again (picture, Word export and WhatsApp text). The exclusion memo used today's date before.
- v185: A can be planned like V (a future A changes nothing until the day comes). Removing an A removes the OUT squares that followed it when no 5 A in a row is left. Today card counts a second supervisor on duty (not the acting one) with the guards. The 4 A warning skips people who are already OUT. Needs attention: stale OUT squares with a Review button.
- v186: Today card: in each shift ONE manager and ONE supervisor count as such (chosen: the supervisor who ran the shift in the bot, else the acting supervisor, else the rank ليلي/نهاري, else the first); any other supervisor or manager on duty counts with the guards. The card shows who was chosen.
- v187: Bot report card Apply: green tick and fade on the applied rows, then a quiet update (no 'Reading…' flash, the scroll position stays). Apply all button turns green.
- v188: new Reports tile 'ASSC sheet' (📋): the pay period in ASSC's own layout, symbols and colours (D for day and night, blue D = DS, X yellow = V/C/SM/VDS/CG, green V = S medical, Z, A, انقطاع/استبعاد, black before joining, yellow after leaving, yellow name = excluded/OUT, blue name = resigned). View, PDF, picture and a data file. Read-only, nothing is written to Gemini.
- v189: ASSC sheet: CG (client grant) is drawn as D, like a worked day (it was X).
- v190: ASSC sheet: DS is drawn as a purple D (#7030a0), no longer blue.
- v191: ASSC sheet: C (casual leave) is drawn as a green V (it was X).
- v192: Assistant card shows Contract strength: Managers 2, Supervisors 2 (+1 relief), Day guards 11 (+2), Night guards 12 (+2). Counts the roster now (not OUT/excluded/resigned past their last day, not future joiners); each line complete ✓ or missing N; relief counted as the people above the contract number; total missing at the bottom. ✕ hides it for today. Numbers can be overridden in RO.f.ct.
- v193: General memos can be filed in folders. In the general memo editor a 'Save in folder' choice: General memos (default), 🏍 ملف الدراجه الناريه (listed under 'Other memos in this file', not in the km table), or folders the owner creates (RO.f.gfd, ➕ New folder). General memos screen shows the folders with counts; an empty folder can be deleted.
- v194: smart folder hint for general memos. While the memo is written the app reads the memo name and text: motorcycle words (دراج / موتوسيكل) suggest ملف الدراجه الناريه; a folder name found in the text suggests that folder; the same word in the memo names of 2+ memos suggests creating a folder and filing them. One tap Yes / No (No is remembered in RO.f.gfn). The folder choice is now one compact row. The General memos screen also offers to move earlier motorcycle memos.
- v195: Performance report (ملف الأداء) button on every contact card. Arabic, one person, read-only, built from stored attendance (pay period by period since joining, max 36), signed penalties/memos (type, date, reason, days deducted; never the memo text), contact card dates. Shows totals, month table, best/worst month, absence record, penalties list, pattern notes, status. View, PDF (multi-page) and picture. Months added later (Excel history import) appear automatically.
v196: Arabic canvas dates read day/month/year from the right (printed year/month/day); report footer 'Designed by Gangahoria'.
v197: app name in the three version places is now 'Gangahoria vNN' (was 'Gangahoria vNN'); counter continues from 196.
v198: 'Designed by Khalid Naguib' on login screen and performance report footer.
v199: every visible 'LMD Gemini' text replaced with 'Gangahoria'; Firebase project id lmd-gemini unchanged.
v200: performance report month table: date range on its own line, taller rows (no overlap).
v201: new shift-start step '🤖 Read the bot report' (id 9, after the WhatsApp report; ticks when read, stored in RO.f.ss[k].b). Day 8 steps, night 7.
v202: bot report list matches people with no code on their card by their id (same rule as the Daily reports), so names show instead of raw ids.
v203: bot report sheet has a Close button; names also matched by roster id.
v204: Memo button on the contract strength card (+ General memos): makes an editable Arabic general-memo draft with the strength and what is missing (snapshot).
v205: fix - Memo button on the contract card and 'Open Daily reports' in the bot report did nothing (inline onclick needs window functions). Now exposed.
v206: contract-strength memo wording: النقص/ناقص/نقص -> العجز/عجز.
v207: Import history tile (More): reads the MONTHLY sheet of the user's own Excel, month from the dates row, preview, maps codes (editable), matches by code then name (review), fills only empty days in p-<pid>; former staff go to hx-<pid>. History only.
v208: performance report also lists imported history months before the Gemini joining date (periods from RO.f.hist; days before joining kept for imported months); 'since' = first record.
v209: Import history matching: code first (Arabic digits normalised), then name when the sheet has no code or the Gangahoria card has no code (strong match, automatic); weaker/conflicting name matches go to the confirm list.
v210: Import history: list of imported months with View (ASSC sheet built from the import: only people with data + former staff with their names) and Remove (clears p-/hx- docs); Replace option on re-import.
v211: Import history reads the ASSC sheet (لاند مارك): dates row 3 from L, code B, name C, national ID D, shift I (ليلية = N); D = worked (D/N by shift), blue-filled D = DS, X = V, V = C, Z = Z, A = A, S (راحة بدون أجر, unpaid) left empty and listed at the end. Several files at once; matched by national ID, then code, then name; unmatched people are asked once (choice remembered in RO.f.hmap); replace mode on. New 'Remove all imported months' button.
v212: supervisor form link (sfLink) also leaves out people who are OUT (rz), resigned (rs) or excluded as of today (sfGone: OUT/exclusion date <= today, resigned last day < today); roster and payroll rules unchanged.
v213: new form العدول عن الاستقالة (type wd, Withdrawal of resignation): fills name/code/shift/role, date of the resignation (from his resignation form) and date of withdrawal; PDF/picture only (no Word template); when signed it cancels an active resignation (c.rs/rsm) only while the pay period of his last day is still open (today < resEnd(rs)), otherwise it is a record only; wdDone flag stops it applying twice. Also includes v212 (supervisor link leaves out OUT people).
v214: Month grid: the date row stays frozen under the sticky header (grid .w is sticky below the header, height set from --hh); OUT marker (ooo) now also shows on today's cell (td.td.out1).
v215: roll-call report (rcCalc): the second officer (not m1) on V counts with the supervisors (strength and rest) and shows (مشرف راحه n/5) in بيان الخوارج; flagged mg so the acting-supervisor selector (ppSup) is not triggered by him. Only for V; other statuses unchanged.
v216: corrects v215. The rule applies to the extra supervisor (the 2nd supervisor of a shift, counted as a guard: EXS), not to officers: when he is on V he counts with the supervisors (strength and rest) and shows (مشرف راحه n/5) in بيان الخوارج; other statuses and officers unchanged; flagged mg so the acting-supervisor selector (ppSup) is not triggered by him.
v216 (also): a manager (officer) on rest/sick/casual/absent shows (مدير ...) in بيان الخوارج / بيان الغياب, like a supervisor shows (مشرف ...).
v217: old memos (history only). New button 'Add old memo' in the archived forms of a card (fmHome): type, past date, subject, penalty text (pen only), note, up to 3 photos (docs 'om_<h>'). Stored in RO.f.om, NOT in RO.fm, so they never touch payroll, exclusions (exMap), resignation, leave, dashboards or Track forms. Performance report (pfBuild) merges them into the forms table, penalty totals, penalty days and patterns, marked (سابق). Backups carry RO.f but not the photos.
v218: new form type 'sk' طلب إجازة مرضيه (Sick leave request): start date, number of days, optional diagnosis, attachments (doctor's prescription / medical report) printed on the pages after the request. Record only: it does not mark Z days or change payroll (lvApply is for 'lv' only). No Word file. Also available in Create form and in Add old memo.
v219: old memos can be viewed, saved as PDF and shared: cover page (type, name, date, subject, penalty, note, attachment count) + one A4 page per photo (omCover/omPages/omPdf/omShare). Buttons View / PDF / Share inside a saved old memo.
v220: old memo photos can be rotated (⟳ on the thumbnail or in the viewer; rotated pixels are saved, so the PDF follows) and opened in a zoom viewer (➖ ➕, scroll, double-tap) from the photo list and from the View pages.
v221: old memo: 💾 Save button inside the photo viewer (saves the memo and the rotated photos, stays in the memo); View / PDF / Share now save the current fields and photos first (omSv(keep)).
v222: old memo photos: every photo is its own full A4 page in View/PDF/Share (omFull, no more two per page); rotate left ⟲ and right ⟳; 🧭 Straighten (omAuto) asks Gemini (same free key as Read ID, the photo goes to Google) how to turn each photo so the header is up and the footer down, and runs by itself when photos are added if the key is set.
v223: App lock (PIN): More > App lock (PIN). 4-6 digit PIN kept only on the phone (localStorage lmd_lk, salted SHA-256; never in Firestore). Locks at app open and after leaving it 0/1/5/15 min. 5 wrong tries = 30 s wait, doubling up to 15 min. Forgot PIN = sign out of Google and remove the lock. No voice, no data sent out.
v224: App lock can also use Face ID / Touch ID: WebAuthn platform passkey created on this device (credential id kept in lmd_lk.f), asked with userVerification required; local gate only, nothing sent anywhere. Turning it on/off needs the current PIN. The PIN stays the backup. Needs https and a device with biometrics.
v225: V exceptions (RO.f.vxc): listed people skip the new-joiner leave rule (jVok returns empty; also clears the over-earned V warnings). Max 5 V per period and max 2 guards on V per shift still apply. Seeded once for the replacement supervisor صبري كمال (RO.f.vxs); edit at More > V exceptions. No payroll change.
- v226: LMS renamed to Mosque (المسجد) in screens, reports, PDFs and help texts; the store point (مخزن LMS) keeps its name and still defaults to 1 on D and 2 on N (tmN). Calculations unchanged.
- v227: v226 rolled back (LMS stays in every label and report). Only the security point 'LMS' in the points list (البوابه الرئيسيه, الإداري, ميديكوم, ... توليب) is now 'المسجد'. مخزن LMS is unchanged: still picked in its own selects (1 D / 2 N default), and bot posts for it still map to the store.
- v228: the old post 'ال ام اس' is gone: custom points and bot posts named ال ام اس now read as المسجد. The bot worker (lmd-tamam) got the same change (POSTS list) and must be pasted into Cloudflare by the owner. مخزن LMS unchanged.
- v229: pinch-zoom inside the ASSC sheet preview only (two fingers zoom, one finger drags, double-tap resets). Exports unchanged.
- v230: pinch-zoom also in the daily roll-call (تمام) report preview (the box scrolls inside, the page stays still). Same gestures as the ASSC sheet.
- v231: the PIN lock is now one PIN for the whole app (synced through RO.f.lk as a PBKDF2 hash + salt, newest change wins; turning it off is also synced). New PINs are exactly 6 digits; old 4-6 digit PINs keep working until changed. Away time and Face ID stay per device. Forgot PIN: sign in again with Google and the PIN is cleared everywhere.
- v232: Google sign-in is step one, the PIN is step two on every device: after sign-in the screen stays covered until the app data says whether a PIN exists, then the PIN keypad shows (cover removed if no PIN, or if loading fails).
- v233: trusted device: a per-device switch in App lock (needs the PIN once) so this device never asks for the PIN (stored only on the device, lmd_lktrust). Other devices still ask; Lock now still works; turning the PIN off clears it.
- v234: bot report card: next to Apply each difference has a Keep <roster value> button that hides it and leaves the roster as it is (saved in RO.f.bi, last 80); a 'Kept as in your roster · n · show again' line brings them back.
- v235: the Bot report sheet shows each guard's full name (was shortened to two words).
- v236: an imported past month in the Month grid shows only people with days that month, plus a read-only 'Former staff' block from the import archive.
- v237: ASSC import reads the job column (مدير / مشرف / فرد ليلي / فرد نهاري); in imported months former staff sit inside their group marked 'Former' (read-only). Re-import a month to store the jobs.
- v238: import's past-month check uses the real current period (not the month being viewed); ASSC sheets with an extra 26th column are accepted (the extra column is dropped).
- v239: the LMS store post is shown as مخزن ال ام اس (app + bot); old saved posts named LMS still match.
- v240: Today's Contract strength card has ⚙ Edit strength: contract number and relief per group (managers, supervisors, day, night); the memo uses them.
- v241: imported months also show roster people who are hidden or resigned now, if they have days in that month.
- v242: ASSC import takes D/N from the file's status column (people rotate) and the job from the job + status columns.
- v243: former staff rows in imported months are highlighted yellow.
- v244: former rows in imported months show A n/5, V n/5 counters and the OUT circles after 5 A; red name
- v245: a removal/resignation/absence date older than the person's (re)joining date is ignored, so a rejoined person is not hidden
- v248: alert bell and Home Screen badge for new supervisor reports (checks bot-<day> docs every minute while open; per device 'seen' kept in gv_alseen)
- v249: Performance report starts at the person's joining month (older imported months with nothing for him are dropped)
- v250: Month PDF no longer stops when a person has an excluded day (EX); the status had no colour and the export failed silently.
- v251: ASSC daily report (التمام) writes (اول يوم عمل) for a new joiner even when no joining date is saved: first marked day in the pay period is today and nothing before it, then today is saved as his joining date.
- v253: new form type نموذج ترشيح موظف (ASSC candidate nomination): the form's person is the nominator (an existing employee: name, job, mobile from his card), the candidate is typed (name, phone, national ID with age worked out from the ID, military status, qualification, job, site, hours, shift, salary 7500 default), ID card photo (front only) is drawn in the ID cell (not saved in the app), the manager's approval signature goes in the يعتمد cell, optional candidate signature and attachments. One person only (not for All employees).
- v256: candidates list (RO.f.cand, ID photo in docs cd_<id>) for people nominated but not hired: add with ID photo, Read ID with the Google Gemini reader, save; the nomination form picks a candidate and fills name, phone, national ID, qualification, military status and the ID photo. Candidates are not in the roster (no counts, no payroll). The v254 Tesseract reader was replaced by the Google reader.
- v258: dated Good/Bad remarks on a person's performance file (ملف الأداء): saved on his contact card as RO.c[id].rmk = [{i,d,t:'g'|'b',w}]; add/edit/delete in the sheet (pfRkA/pfRkE/pfRkS/pfRkD), shown on the PDF and Picture as سجل الملاحظات plus a count line under the boxes.
- v259: performance file (ملف الأداء) starts from the date he joined this site (card field d, 'Joined this site'); the older company date (dc) is only the fallback when no site date is saved.

v260: Month grid on iPhone: the page no longer scrolls in the Month grid; only the grid box scrolls, sized from under the header to the tab bar (fitW), so the date row stays frozen at its top (v214's header-height measurement came out short on iPhone and hid the date row behind the header).
- v261: overtime (الاضافي sheet and PDF) adds the unused leave as soon as the night roll-call of the period's last day is signed by both (locked snap '<last day>_n'), not only after 8:00 am the next day (pClosed in extra()). Payroll still uses pEnded().
- v262: overtime (الاضافي) days deserved can be edited per person and period: tap his number in the الاضافي column, type days (0.5 steps), Save or Reset to calculated; stored in RO.f.otx['<YYYY-MM>_<id>']; extra() returns it (grid, PDF) and pyRows uses it for the overtime pay; edited numbers show orange and underlined; a frozen month blocks editing.
- v263: a run of A continues over the pay-period boundary (25th to 26th): aPre counts the A days just before the period; the roster shows e.g. 5/5 on the 26th (aMap), payroll charges only the extra step (pyAbs: 5 in a row = 11 units minus the 9 already charged for 4), and marking/removing an A uses the carried count for the 5-in-a-row OUT rule.
- v267: motorcycle memo / file: odometer numbers ignore decimals (bkNum cuts at the first . or Arabic decimal sign, so 13829.8 is 13829); the km since the last service is a whole number.
- v268: bot card Apply all confirmation lists every name (was cut at 8).
- v271: More → Candidates (cdListOpen): list of nominated people, each with Open and a green Hired button; Hired asks one yes/no using job and shift from his nomination form (cdInfo), else asks category and shift; the hired person gets joining date today (card d). Back from a candidate returns to the list.
