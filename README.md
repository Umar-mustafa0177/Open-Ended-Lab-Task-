# 🚨 Emergency Alert App

A fully functional, modern Android application built with Java and Android Studio. This app allows users to report emergencies with detailed information and view them in a prioritized list.

## 🌟 Features

- **Home Dashboard**: Quick navigation to report or view emergencies.
- **Advanced Reporting**: 
  - Input Title and Description.
  - Select Emergency Type (Fire, Medical, Police, etc.).
  - Set Priority Level (Low, Medium, High).
- **Emergency List (RecyclerView)**:
  - Material Design **CardView** layouts.
  - **Priority Indicators**: Visual color-coding (Red for High, Orange for Medium, Green for Low).
  - Individual delete functionality with background thread safety.
- **Local Notifications**: Instant notification alert when a new emergency is reported.
- **Settings Screen**:
  - Toggle notifications on/off using SharedPreferences.
  - **Clear All** feature to wipe the database with a confirmation dialog.
- **Robust Storage**: Uses **Room Database** for persistent and reliable data management.
- **Performance**: Optimized with `ExecutorService` and `Handlers` to prevent **ANR (App Not Responding)** errors.

## 🛠️ Technical Stack

- **Language**: Java
- **Database**: Room Persistence Library (AndroidX)
- **UI Components**: Material Design (Google), CardView, RecyclerView, TextInputLayout.
- **Threading**: ExecutorService, Threads, and UI Handlers.
- **Notifications**: NotificationManager & NotificationChannel (Android O+ support).
- **Preferences**: SharedPreferences for user settings.

## 📂 Project Structure

- `MainActivity.java`: The entry point with navigation buttons.
- `ReportActivity.java`: The form to submit new emergencies.
- `EmergencyListActivity.java`: Displays the list of all reports.
- `SettingsActivity.java`: Manage app preferences and data.
- `Emergency.java`: Room Entity (Database Model).
- `EmergencyDao.java`: Data Access Object for Room.
- `AppDatabase.java`: Room Database class with Singleton pattern.
- `EmergencyAdapter.java`: Custom adapter for the RecyclerView with Priority logic.
- `NotificationHelper.java`: Utility class for managing local alerts.

## 🚀 How to Run

1. Open **Android Studio**.
2. Select **Open an Existing Project** and navigate to this folder.
3. Sync the project with **Gradle** files.
4. Ensure you are using **JDK 11** or higher in Gradle settings.
5. Run the app on an Emulator or a physical device (Minimum SDK 24).

## 📝 License

This project is created for educational purposes as an Emergency Alert System prototype.
