# HabitHero User Manual

## 1) What HabitHero is
HabitHero is a daily habit-tracking app designed to help you build consistency through simple routines, daily check-ins, and progress analytics. It stores your data locally on your device, so your habits remain available even when offline.

---

## 2) Before You Start
- **Supported app type:** Flutter mobile app (Android/iOS style experience).
- **Data storage:** Local SQLite database on your device.
- **First launch behavior:** If no user profile exists yet, HabitHero starts with onboarding; otherwise it opens directly to the dashboard.

---

## 3) First-Time Setup (Onboarding)
On first launch, follow these screens in order:

1. **Welcome screen**
   - Tap **Get Started**.
2. **Choose Focus**
   - Select one or more focus areas such as Vitality, Performance, Creativity, Mindfulness, Knowledge, or Technical.
   - Tap **Continue** to save your selected focus areas.
3. **The Hero’s Name**
   - Enter the name you want the app to use for your profile.
   - Continue to open your dashboard.

> Tip: On later launches, you usually skip onboarding and go straight to the dashboard.

---

## 4) Main Navigation
HabitHero uses a bottom navigation bar with these sections:

- **Target** → Dashboard (your daily habit list)
- **Labs** → Analytics view
- **Circles** → Placeholder (not active yet)
- **Setup** → Placeholder (not active yet)

---

## 5) Dashboard (Daily Tracking)
The Dashboard is your primary workspace.

### 5.1 Date selection
- Scroll the horizontal date strip and tap a day to view that day’s habits.
- Habit status and available actions depend on the selected date and current time window.

### 5.2 Time filters
- Filter by **All**, **Morning**, **Afternoon**, or **Evening** to focus on a specific schedule.

### 5.3 Completing a habit
- Tap the completion control on a habit card to mark it done.
- Completed habits are treated as finished for that day and are sorted accordingly.

### 5.4 Missed behavior
- Habits can automatically become **Missed** if their time window has passed (or if you’re viewing a past date and the habit was not completed).
- Missed items are considered finished and moved lower in sorting.

### 5.5 Habit action menu
Open a habit’s action sheet to access:

- **Edit Configuration** → change title/details/settings
- **Skip for Today** → removes it from today only and it returns tomorrow
- **End Habit Series** → permanently removes future tracking for that habit

---

## 6) Creating a New Habit
From the Dashboard, create habits using the creation flow:

1. Open **Create Habit**.
2. Pick a focus area/template.
3. Configure habit details (name, icon color, time-of-day, reminder toggle, optional end date).
4. Save.

Important behavior:
- Habit names are checked for duplicates in the same time slot.
- If you create a habit after its chosen slot has already passed today, HabitHero schedules it to effectively start the next day.

---

## 7) Editing an Existing Habit
When editing a habit, you can update:
- Title
- Focus area
- Time-of-day
- Icon/color
- Reminder toggle
- End date

Save to apply changes immediately.

---

## 8) Labs (Analytics)
The **Labs** screen provides performance insights such as:

- Recent completion trend chart (with timeframe filters)
- Average consistency / completion rate
- Top current streak habits
- Difficulty index for low-success habits
- Time-of-day performance comparison
- Momentum and drop-off indicators

Use Labs to spot which habits are improving and which need adjustment.

---

## 9) Notifications & Reminders
Habit settings include a reminder toggle in configuration. Behavior depends on the app’s current implementation and device-level notification permissions.

---

## 10) Data & Persistence
- HabitHero stores users, habits, daily logs, and selected targets in local SQLite tables.
- Deleting a habit removes its related daily log entries.
- App start date is tracked locally for timeline behavior.

---

## 11) Troubleshooting
### Problem: I can’t see my habit for today
Possible causes:
- It was skipped for today.
- It has already been marked completed.
- Its end date has passed.
- A time filter is hiding it (switch to **All**).

### Problem: I cannot edit/complete a missed habit
Some states are intentionally locked once a habit is marked missed for a completed/past time window.

### Problem: I ended a habit by mistake
“End Habit Series” is intended as a permanent stop. Recreate the habit if needed.

---

## 12) Quick Daily Routine (Recommended)
1. Open **Target** in the morning.
2. Complete habits as you go throughout the day.
3. In the evening, review unfinished items.
4. Open **Labs** once daily or weekly to review trends.
5. Adjust habit configuration based on what’s working.

---

## 13) Glossary
- **Focus Area:** A category used to group similar habits.
- **Streak:** Number of consecutive successful days for a habit.
- **Missed:** A habit not completed before its window closed.
- **Labs:** Analytics section that summarizes your habit performance.
