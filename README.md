Davao Oriental State University
College of Computing and Information Sciences
ITMSD 2 — Advance Mobile Application Development

USER MANUAL
Application Usage Guide

Second Semester, Academic Year 2025–2026
Group: HabitHero Development Team

---

1. App Overview

App Name: HabitHero

HabitHero is a mobile habit-tracking application that helps users build and maintain daily routines. It is designed for students and individuals who want to monitor personal goals such as study, fitness, health, or productivity habits. Its main purpose is to make habit management simple through creating, viewing, updating, deleting, and tracking records in one app.

---

2. Installation

2.1 Prerequisites

• Android device running Android 8.0 (API 26) or higher
• OR Android emulator via Android Studio
• Internet connection for downloading dependencies

2.2 Setup Steps

1. Clone the repository:
   git clone https://github.com/erlyx-12345/HabitHero.git

2. Navigate to project folder:
   cd HabitHero

3. Install dependencies:
   flutter pub get

4. Run the application:
   flutter run

---

3. Feature Walkthrough

3.1 Home / List Screen

The main screen shows the list of existing habits and gives users quick access to their records. Users can scroll through the list, check progress, and tap a specific item to open its full details.

SCREENSHOT — HOME / LIST SCREEN
Screenshot 1

Step-by-step:

1. Open the application.
2. The Home screen will display the list of available records/items.
3. Tap any item to view more details.

---

3.2 Create New Record

Users can add a new habit record by opening the create form and entering all required details.

SCREENSHOT — CREATE NEW RECORD
Screenshot 1

Step-by-step:

1. Tap the Add or Create button.
2. Enter the required information in the form fields.
3. Tap Save to create the new record.

---

3.3 View Record Details

Users can view complete information about a selected habit, including description and progress-related data.

SCREENSHOT — VIEW RECORD DETAILS
Screenshot 1

Step-by-step:

1. Open the Home/List screen.
2. Tap a record from the list.
3. The details page will appear showing full information.

---

3.4 Edit Record

Users can update an existing record to correct or improve the saved details.

SCREENSHOT — EDIT RECORD
Screenshot 1

Step-by-step:

1. Open a record from the list.
2. Tap the Edit button.
3. Modify the information.
4. Tap Save to update the record.

---

3.5 Delete Record

Users can remove a record they no longer need using the delete option in the record view.

SCREENSHOT — DELETE RECORD
Screenshot 1

Step-by-step:

1. Open a record.
2. Tap the Delete button.
3. Confirm the deletion when prompted.

---

3.6 Search / Filter

Users can quickly find specific records by typing keywords in the search field or applying available filters.

SCREENSHOT — SEARCH / FILTER
Screenshot 1

Step-by-step:

1. Tap the search bar on the Home screen.
2. Enter the keyword or filter criteria.
3. The list will update to show matching results.

---

4. Troubleshooting

Problem: App won't start
Possible Cause: Dependencies were not installed properly
Solution: Run flutter pub get and restart the application

Problem: Data not saving
Possible Cause: Required fields are empty
Solution: Ensure all required fields are filled before saving

Problem: App crashes during use
Possible Cause: Device compatibility or outdated dependencies
Solution: Update dependencies and restart the app

---

5. FAQ

Q: How do I reset the database?
A: Reinstall the application or clear the app data from the device settings.

Q: Can I use the app offline?
A: Yes, the app can function offline depending on the implemented features.

Q: How do I export my data?
A: Use the export feature inside the app settings if available.
