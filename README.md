# Momentum 2027

A study and productivity dashboard that keeps the whole day on one clean page. Built by **Codih**, with help from Claude.

![Momentum's Today page](screenshot.png)

## What it does

**Today**
- Focus timer with Pomodoro, 52/17, Deep 90, Flow and "Just 5" modes, ambient sound, full screen and a floating window
- Three main tasks a day, with the hardest one first
- Habits with streaks, a water tracker, a day plan and a sleep log
- Spaced repetition: topics return after 1, 3, 7, 16 and 35 days
- XP, levels, coins and rewards you set yourself

**Board:** drag-and-drop task columns and an urgent/important matrix

**Progress:** SGPA planner, Codeforces practice log, weekly boss fights, Sunday review and badges

**Gym:** a weekly muscle split that adapts to your workout and body weight logs

It also has 9 colour themes and 5 interface styles, including a true black OLED mode with a full-screen timer that reduces burn-in risk.

## Privacy

There is no account, no server and no tracking. Everything you enter stays in your own browser. Use **Settings → Download backup** to keep a copy or move to another device.

## Run it

It is plain HTML, CSS and JavaScript with no build step. From this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Install it

Open the site in Chrome or Edge, then use the install icon in the address bar or **Settings → Install on this computer**. It works offline after the first visit.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Offline support |
| `manifest.webmanifest` | Name and icons for the installed app |
| `fonts/` | Bundled fonts and their licences |

## Notes

- Grade projections are estimates. BITS grading is relative, so each course has an A cutoff you set yourself.
- The gym plan is general information, not medical advice.
- Fonts: Gabarito, Figtree, Kalam and Jersey 10, all under the SIL Open Font License.
