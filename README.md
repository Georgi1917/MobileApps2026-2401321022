# Student Planner

An Android app that helps students organize their **tasks**, **exams** and **weekly class schedule** in one place. Everything is stored locally on the phone, works offline, and needs no account.

Built with **Kotlin**, **XML layouts**, **Material 3** and **Room**. No Jetpack Compose, no complicated architecture, just simple Activities that are easy to read and learn from.

---

## Table of Contents

1. [Idea](#idea)
2. [How It Works](#how-it-works)
3. [Architecture](#architecture)
4. [User Flow](#user-flow)
5. [Steps to Run](#steps-to-run)
6. [Test Accounts](#test-accounts)
7. [Screenshots](#screenshots)
8. [APK](#apk)

---

## Idea

Students juggle homework deadlines, upcoming exams and a weekly timetable, usually across notes apps, chat messages and paper. **Student Planner** puts all of it in a single, clean app:

- See at a glance what is due soon and how much work is already done.
- Never lose track of how many days are left until an exam.
- Look up today's classes in two taps.
- Share a task with a classmate by showing a QR code.

The goal of the project is also educational: the code is intentionally simple (Activities, XML, Room, a few helper functions) so a beginner can follow every part of it.

---

## How It Works

### Dashboard
- Greeting that depends on the time of day, plus today's date.
- Task numbers: total, completed and pending.
- A progress bar showing the percentage of completed tasks.
- The 3 closest task deadlines (shown as "Today", "Tomorrow", "In 5 days" or "2 days overdue").
- The next 3 upcoming exams.
- Buttons to open Tasks, Exams, Schedule and Statistics.

### Tasks
- Create, edit, delete and mark tasks as completed.
- Each task has a **title**, **description**, **subject**, **deadline** (date picker) and **priority** (Low, Medium, High).
- Unfinished tasks come first, sorted by deadline. Completed tasks move to the bottom and are crossed out.
- The title is required, everything else is optional.

### QR Code Sharing
- Open a task and tap **Share Task as QR** to generate a QR code with the title, subject, description, deadline and priority.
- On another phone, tap **Scan QR** in the Tasks screen. The app shows a **preview** of the scanned task and asks whether to import it.
- Importing always creates a **new task** with a new ID, so existing tasks are never overwritten.
- Invalid QR codes (a website, a random code, broken data) show an error message and nothing is saved.

### Exams
- Create, edit and delete exams with **subject**, **date**, **time**, **location** and **notes**.
- Sorted by date, closest exam first. Finished exams move to the bottom and are marked "Finished".
- Each exam shows the days remaining ("Today!", "Tomorrow", "In 12 days"). It turns red when the exam is within a week.

### Weekly Schedule
- Select a day (Mon to Sun) with the chips at the top. The app opens on today's day.
- Shows all classes of the selected day, sorted by start time.
- Create, edit and delete classes with **subject**, **day of the week** (dropdown), **start time**, **end time** (24-hour time picker), **room** and **teacher**.
- The end time must be after the start time.

### Statistics
- Total, completed, pending and overdue tasks.
- Number of upcoming exams (finished exams are not counted).
- A progress bar with the task completion percentage.

### Settings
- Choose between **Light**, **Dark** or **System default** theme.
- The choice is saved in `SharedPreferences` and applied every time the app starts.

---

## Architecture

The project uses a deliberately simple structure: **Activities + XML layouts + Room**.

```
 ┌────────────────────────────────────────────────────────────┐
 │  Activities (screens)                                      │
 │  MainActivity, TasksActivity, ExamsActivity,               │
 │  ScheduleActivity, SettingsActivity, StatisticsActivity,   │
 │  TaskFormActivity, ExamFormActivity, ScheduleFormActivity, │
 │  TaskQrActivity                                            │
 └───────────────┬─────────────────────────┬──────────────────┘
                 │ shows lists with        │ reads / writes
                 ▼                         ▼
        ┌────────────────┐        ┌───────────────────────┐
        │ Adapters       │        │ Room Database         │
        │ (RecyclerView) │        │ AppDatabase + DAOs    │
        └────────────────┘        └───────────────────────┘
```

### Main building blocks

| Part | Files | Purpose |
|---|---|---|
| **Screens** | `*Activity.kt` + `activity_*.xml` | One Activity per screen, connected with simple `Intent`s |
| **Entities** | `Task.kt`, `Exam.kt`, `ScheduleItem.kt` | Room tables |
| **DAOs** | `TaskDao.kt`, `ExamDao.kt`, `ScheduleDao.kt` | Insert, read, update and delete queries |
| **Database** | `AppDatabase.kt` | Room database (version 3) with migrations 1→2 and 2→3 that keep user data |
| **Adapters** | `TaskAdapter.kt`, `ExamAdapter.kt`, `ScheduleAdapter.kt` | Simple `RecyclerView` adapters with `item_*.xml` rows |
| **Helpers** | `NavigationHelper.kt`, `ThemeHelper.kt`, `DateHelper.kt`, `TaskQrHelper.kt` | Small shared functions (bottom navigation, theme, "days remaining" text, QR encode/decode) |
| **App class** | `StudentPlannerApp.kt` | Applies the saved theme at startup |

### Data model

| Table | Fields |
|---|---|
| `tasks` | `id`, `title`, `description`, `subject`, `deadline`, `priority`, `isCompleted` |
| `exams` | `id`, `subject`, `examDate`, `examTime`, `location`, `notes` |
| `schedule_items` | `id`, `subject`, `dayOfWeek` (1 = Monday ... 7 = Sunday), `startTime`, `endTime`, `room`, `teacher` |

Dates are stored as `yyyy-MM-dd` and times as `HH:mm`. Because of this format, sorting them as plain text sorts them chronologically.

### Database and threading
Room does not allow database work on the main thread. All database calls run on **one shared background thread** (`Executors.newSingleThreadExecutor()` in `AppDatabase`) and then update the screen with `runOnUiThread`. Operations run in order, so a "delete" is always finished before the list reloads. No coroutines are needed.

### Other design choices
- **Navigation:** a Material 3 `BottomNavigationView` on the main screens, wired up once in `setupBottomNavigation()`.
- **Theming:** Material 3 DayNight theme with light and dark color resources (`values/colors.xml` and `values-night/colors.xml`).
- **QR codes:** the task is converted to a small JSON text (built in Android's `org.json`), encoded as UTF-8, and drawn as a QR code with ZXing.

### Main dependencies

| Library | Used for |
|---|---|
| Material Components 1.12.0 | Material 3 UI |
| AppCompat 1.7.0 | Activities and theme switching |
| Room 2.8.4 (with KSP 2.3.13) | Local database |
| ZXing Android Embedded 4.3.0 | QR code generation and the camera scanner |

---

### Typical use
1. Open the app and look at the **Dashboard** to see what is due.
2. Go to **Tasks**, tap **Add task**, fill in the form and save. Tick the checkbox when the task is done.
3. Go to **Exams**, add an exam and watch the days-remaining counter.
4. Go to **Schedule**, add your classes, then tap a day chip to see that day's timetable.
5. Open **Statistics** from the dashboard to see your progress.
6. Optionally share a task with a friend: open the task, tap **Share Task as QR**, and let them tap **Scan QR** on their phone.
7. Change the look of the app under **Settings**.

---

## Steps to Run

### Requirements
- A recent version of **Android Studio**
- JDK 17 or newer (the JDK bundled with Android Studio is fine)
- Android **7.0 (API 24)** or newer on the device or emulator
- A real phone is recommended for testing the QR scanner (it needs a camera)

### Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/Georgi1917/mobile_project.git
   ```
2. **Open the project** in Android Studio (**File → Open**, then select the project folder).
3. **Wait for the Gradle sync** to finish (a progress bar at the bottom). If it asks, click **Sync Now**.
4. **Choose a device**
    - Emulator: **Tools → Device Manager → Create Device**, or
    - Real phone: enable **Developer options** and **USB debugging**, then plug it in.
5. **Run the app** with the green **Run ▶** button.
6. On first use of **Scan QR**, allow the camera permission.

### Troubleshooting
- **Gradle sync fails:** check your internet connection and use **File → Sync Project with Gradle Files**.
- **App crashes right after a database change:** uninstall the app from the device once and run it again, so Room can create a fresh database.
- **QR scanner opens sideways:** make sure the `CaptureActivity` entry with `screenOrientation="fullSensor"` is present in `AndroidManifest.xml`.
- **Unresolved reference to `R`:** run **Build → Clean Project**, then rebuild.

---

## Test Accounts

The app has **no login, no registration and no accounts**. It is a single-user, offline app and all data stays on the device, so test accounts are not needed.

To try the app quickly, add some sample data:

| Screen | Sample entry |
|---|---|
| Tasks | "Math homework", subject "Mathematics", deadline in 3 days, priority **High** |
| Tasks | "Read chapter 5", subject "History", no deadline, priority **Low** |
| Exams | "Physics", date in 10 days, time `09:30`, location "Room 204" |
| Schedule | "Programming", Monday, `08:30` to `10:00`, room "Lab 3", teacher "Mr. Smith" |

Tips for testing:
- Tick a task as completed and watch the dashboard progress bar change.
- Set a task deadline in the past to see "overdue" on the dashboard and in Statistics.
- Switch themes under **Settings**, then close and reopen the app to confirm the choice is remembered.
- Close the app completely and reopen it to confirm all data is still there.

---

### Build the APK yourself
1. In Android Studio, choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
2. When the build finishes, click **locate** in the notification.
3. The file is at:
   ```
   app/build/outputs/apk/debug/app-debug.apk
   ```

---

## Author

Created by **Georgi Georgiev** as a student project.
