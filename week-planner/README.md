# Family week and rides planner

Open `week-planner.html` in a browser. One file, works offline.

- People: names, and who can drive.
- Events: day, start and end time, who, what, where, and the ride (a driver, "needs a driver", or none).
- Shows the week, a list of rides that still need a driver, and each driver's rides.
- **Print** prints the week. **Add to my calendar** saves an `.ics` file for the week that Apple
  Calendar, Google Calendar and Outlook can import. Timed events use local (floating) time.
- **Paste a list of events** reads lines like `2027-01-12 | 15:30 | Alex | Soccer practice | Park field`
  (date, 24-hour time or "all day", who, what, optional place). This is the "Calendar" format the
  school email digest writes.
- Saves in the browser's local storage. **Save plan file** and **Open saved plan** use a JSON file.
