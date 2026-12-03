# DDL Manager

## v5.1.2 · November 22, 2026

Open **Quick tools → Today’s diary** to write today’s entry. In the monthly calendar, choose **Write** or **Read** on a date to add, review or edit its entry. The day view opens the same entry. Each local account has its own diary.

[Download v5.1.2](https://github.com/J0ey2ou/ddl-manager/releases/tag/v5.1.2)

## Previous release · v5.1.1 · October 31, 2026

Three redesigned illustrated share posters with responsive portrait, square and landscape layouts. First-use, account-scoped guides for 28 pages and views; reopen them from the right tool rail. All nine skins now style both sidebars and tutorial dialogs.

[Download v5.1.1](https://github.com/J0ey2ou/ddl-manager/releases/tag/v5.1.1) · [Design and verification](docs/share-guides-v511-2026-10-31.md).

## Previous release · v5.1.0 · October 31, 2026

A soft blue interface with consistent typography and icons; previous-night daily push snapshots; optional self-hosted cloud scheduling; three illustrated time-sharing posters; project stage templates; weekly reviews; notification update proposals; and shared calendar theme filters.

[Download v5.1.0](https://github.com/J0ey2ou/ddl-manager/releases/tag/v5.1.0) · [Implementation and verification](docs/next-update-2026-10-31.md). Cloud scheduling requires your own deployment and credentials; real WeChat delivery has not been verified. Existing account data is preserved through incremental migration.

## Previous release · v5.0.0 workspace update · October 23, 2026

Tasks, planning, focus and habits now work together: nested lists, undated tasks, categories, templates, dependencies, checklists, attachments, task-linked timers with optional artwork, editable time history, separate habits, day/week/year/agenda/Gantt views, execution blocks and private PNG/SVG review exports. Verified automatic backups, restart-only restore previews, recycle bin, persistent undo and health checks protect local data.

The right tool rail is customizable; Ctrl+K opens global search. Stable-ID file synchronization reviews conflicts and deletions. WebDAV, LAN mobile/shared lists and external AI are optional and require explicit setup. Network providers and real mobile devices have not been certified merely by passing local tests. See the [implementation and verification report](docs/productivity-v500-2026-10-23.md).

[Download v5.0.0](https://github.com/J0ey2ou/ddl-manager/releases/tag/v5.0.0) · [Release notes](RELEASE_NOTES.md). Start with **Workspace / Calendar / Focus / Habits**, or open **More → Data & recovery / Sync & connections / Guide**.

## Previous release · v4.4.3 · October 21, 2026

**Copy and paste calendar items with the right-click menu.** Right-click an item, choose Copy item, then right-click a destination day and choose Paste. Switch months before pasting if needed. The independent, unfinished copy keeps the title, time, category and notes; the original remains unchanged. Undo removes the copy. Includes the fit-to-window calendar and previous hierarchy fixes.

[Previous version v4.4.3](https://github.com/J0ey2ou/ddl-manager/releases/tag/v4.4.3) · [Release notes](RELEASE_NOTES.md) · [Copy/paste test report in Chinese](docs/calendar-copy-2026-10-21.md)

Exit the app from the tray and back up your `data` folder before upgrading. Keep existing data when installing over the previous version.

[简体中文](README.md) | **English**

## Version and requirements

- **Current version: v5.1.2 · Daily diary**.
- **2026-10-17:** The desktop UI now communicates directly inside the app, without a local HTTP server or TCP connection. Python and dependencies are bundled; users do not need to install Python or configure an environment.
- **Operating system:** Windows 10 version 2004 or later / Windows 11.
- **Architecture:** 64-bit x64.
- **Runtime:** Microsoft WebView2. The recommended installer includes the full offline runtime installer. The portable edition requires WebView2 to be installed on your computer.
- **Installation location:** Any writable folder on C:, D:, E:, or another drive.

## Download and installation

### [Download the installer (recommended)](https://github.com/J0ey2ou/ddl-manager/releases/download/v5.1.2/DDLManager-v5.1.2-bugfix-20261203-Setup-x64.exe)

[Download the portable ZIP](https://github.com/J0ey2ou/ddl-manager/releases/download/v5.1.2/DDLManager-v5.1.2-bugfix-20261203-windows-x64.zip) · [All releases](https://github.com/J0ey2ou/ddl-manager/releases)

The recommended installer includes the full offline WebView2 installer. Download it, then double-click to install.

| File | When to use it |
| --- | --- |
| [**DDLManager-v5.1.2-bugfix-20261203-Setup-x64.exe**](https://github.com/J0ey2ou/ddl-manager/releases/download/v5.1.2/DDLManager-v5.1.2-bugfix-20261203-Setup-x64.exe) | Recommended. Includes the full Microsoft WebView2 offline installer. |
| [**DDLManager-v5.1.2-bugfix-20261203-windows-x64.zip**](https://github.com/J0ey2ou/ddl-manager/releases/download/v5.1.2/DDLManager-v5.1.2-bugfix-20261203-windows-x64.zip) | For computers with WebView2 installed. Extract the entire archive before running the app. |

1. Download and run the Setup file. Choose a writable folder on any supported drive. The default location is within the current Windows user's local application directory.
2. If WebView2 is missing, Setup installs the bundled runtime automatically.
3. Open DDL Manager from the desktop or Start menu. Create a local account on first use.
4. Enable the floating window, startup option, and shortcuts in Settings as needed.

Once downloaded, the installer works offline. Local schedules, recognition, statistics, and file-based schedule transfers do not require an internet connection. Microsoft To Do, WebDAV and external AI require internet access and your own configuration.

For the portable edition, extract the entire ZIP and keep `DDLManager.exe`, `_internal`, and `fresh-install.flag` together. Do not run the app from inside the ZIP. **Code → Download ZIP** downloads this repository's documentation. The automatically generated **Source code (zip / tar.gz)** release archives are also not application installers. Use the download links above to install the software.

## Local operation, privacy and upgrades

The main window, floating window and quick capture window now call local application logic directly through WebView2. The desktop UI no longer starts an HTTP server, opens a listening port or connects to 127.0.0.1. This removes the UI loopback startup step that could raise WinError 10060 in previous builds.

Both distributions include Python and application dependencies. Users do not need Python, pip or a development environment. The recommended Setup also includes the full offline Microsoft WebView2 installer. Supported platforms remain Windows 10 version 2004 or later and Windows 11 x64.

Local schedules, recognition, focus sessions, habits, statistics, reminders and file synchronization work offline. Microsoft To Do, WebDAV and external AI require explicit configuration and use. AI displays the outgoing content for confirmation before each request. Mobile access and shared lists are disabled by default; manually enabling them starts a separate LAN service and requires the computer to keep running. The optional ChatGPT / Dot integration also requires manually enabling its separate local MCP endpoint; see [DOT_SETUP.md](DOT_SETUP.md).

Before upgrading, exit the app from the tray and back up your `data` folder. Install to the existing location, or preserve `data` when replacing portable program files. Existing accounts, schedules, saved ideas and focus creations remain in the local database.

## Features

Keep daily plans, classes, and deadlines together: review upcoming work on the home page, reschedule items in the calendar, organize your day on a timeline, and check progress from a desktop floating window. DDL Manager includes local text and image recognition, completion statistics, schedule transfers between computers, and Microsoft To Do synchronization.

### 1. Schedules and tasks

- **Deadlines:** Set a title, date, and time for each item. Remaining time, urgency colors, and progress bars help you see what needs attention.
- **Home page:** View tasks and all unfinished standalone schedule items in deadline order, including today's plans, future plans, and overdue items.
- **Categories:** Use automatic category suggestions, create custom categories, assign multiple categories, and filter your list.
- **Parent tasks and subtasks:** Break larger tasks into smaller steps and track their completion. A subtask's deadline cannot be later than its parent's deadline.
- **Recurring tasks:** Schedule daily, weekly, or monthly tasks.
- **Quick date presets:** Set deadlines using options such as tonight, tomorrow, the weekend, or next week.
- **Everyday actions:** Edit, delete, complete, and reopen items. Deadline tasks also support batch completion, deletion, and category changes.

### 2. Text, image, and timetable recognition

- **Chinese text parsing:** Split text into multiple items and recognize dates, common time expressions, numbered lists, and shared dates.
- **Image OCR:** Select or paste an image to recognize its text locally and preview the resulting items.
- **Timetable import:** Preview and adjust classes by semester start date, weekday, time slot, and teaching week, then import them together.
- **Review before adding:** Edit titles, times, and item types in the preview. Select the items to add; the list below updates immediately.
- **Clipboard shortcut:** Copy text or an image in another app, then open a separate recognition window using a shortcut, the system tray menu, or the floating window menu.

For example, enter this Chinese text:

```text
明天下午完成三件事：1.整理资料；2.准备演示；3.检查清单
```

It means “Complete three things tomorrow afternoon: organize materials, prepare a presentation, and check the checklist.” The app splits it into separate items with a shared date and time. You can edit the recognized results before adding them. Text parsing rules and OCR models are bundled with the app; no AI API is required, and images are processed locally rather than uploaded.

### 3. Calendar and drag scheduling

- The monthly calendar combines deadline tasks and schedule items, showing linked items without duplicates.
- The monthly calendar fits the available window width and height, including months with four to six rows. Dates, task text, and controls scale together.
- Each date previews **two items**. Expand “N more items” and scroll within that date to see the rest without increasing the height of the month.
- Drag an item to another date to reschedule it while preserving its time and the page's scroll position. A preview of the task bar follows the pointer, and the home page updates after the move.
- Filter by category, switch months, or return to the current month.
- Click a deadline task to edit it, or a schedule item to open its date. Date cells also show completion counts and holiday information.

### 4. Daily plans and timeline

- View a day's schedule, planning blocks, and tasks due that day in one place.
- Set start times, end times, and notes for plans, then view them on the daily timeline.
- Add items manually or create several at once with the quick parsing feature.
- Edit, complete, reopen, and delete items, with changes reflected on the home page, calendar, and statistics pages.

### 5. Completion records and statistics

- Distinguish unfinished, completed, overdue, completed-on-time, and completed-late items.
- Use `✓` to mark an item completed on time and `!` to mark it completed late. You can also record completion status for past items.
- View task counts, completion counts and rates, on-time rates, overdue counts, and efficiency scores.
- Compare annual and monthly results, category statistics, and progress on larger tasks.
- The completion heatmap uses actual completion dates. Statistics include standalone schedule items and avoid double-counting plans linked to deadline tasks.

### 6. Transfer schedules between computers

In v5.0.0, **More → Sync & connections** adds stable-ID synchronization for tasks, plans, lists, templates, checklists and dependencies. It compares local and remote changes against the previous synchronization baseline, then lets you review conflicts and deletions before applying them. Use manual file exchange or optional HTTPS WebDAV with ETag conditional writes. These exchange files exclude attachments, focus records, habits and account credentials; use **Data & recovery** for complete backups.

The legacy schedule import and export below remain available for existing `.ddl.json` files:

**Export schedules** and **Import schedules** appear in the fixed right tool rail. A short explanation appears on first use.

1. Sign in to your local account on computer A, choose Export schedules, and save a `.ddl.json` file.
2. Copy the file to computer B using a USB drive or another method of your choice.
3. Install DDL Manager and sign in to a local account on computer B. Choose Import schedules and select the file.
4. Review the numbers of new and matching items. For category conflicts, choose whether to keep the local category or use the imported one, then confirm.

**Matching and import rules:**

- **Same title and date:** Synchronize completion status and completion time from the file, including on-time completion, late completion, and reopening. Leading and trailing spaces in titles are ignored.
- **Other items:** Add them as new entries. Items found only on the receiving computer remain unchanged.
- **Category conflicts:** Resolve them individually in the confirmation dialog.
- **Repeated imports:** Importing the same file does not add duplicates. If multiple items share a title and date, matching prefers the same item type and exact time, then pairs entries individually.
- **Preserved content:** Existing items retain their local times, notes, and types. New entries carry their categories, notes, recurrence settings, history, and valid parent relationships. Linked plans are transferred with their deadline tasks. If a local parent has an earlier deadline, the imported subtask is kept as a standalone item.
- **Undo:** The home page updates after confirmation. Undo the entire import with “Undo: Import schedules.” Cancelling the preview leaves existing items unchanged.

Exports contain schedules for the current account, without login information or application settings. This is a manual file transfer feature; it does not connect to the internet automatically. Each file may be up to 10 MB and contain up to 10,000 items plus 10,000 linked plans.

### 7. Focus timers, creations and session records

Open **Focus** and start a timer directly, with or without linked tasks. A house, farm or photo puzzle is an optional reward, not a requirement. Creations use a target of **1–200 successful sessions**. Countdown timers support **1–180 minutes**; count-up and break timers are also available. Completed sessions save their records and add a brick, plant or puzzle piece when a creation is selected.

- **House:** Build a cottage one brick at a time, with a completed-house reveal.
- **Farm:** Choose from 20 locally illustrated plants before each session, with growth and gentle sway animations.
- **Photo puzzle:** Import a local JPG, PNG, or WebP image (up to 10 MB and 24 megapixels). It is divided into exactly the chosen number of pieces; each successful session animates one piece into place and restores its color.
- **Floating timer:** Right-click the floating window to open focus timing or the collection. Choose a countdown, progress bar, or C4-style countdown with a completion effect. Pause, resume, and end sessions from either window.
- **Persistence:** Creations, imported images, and focus records are saved per local account. Each session may use no creation or one selected creation; creation targets are fixed at creation. Paused or abandoned sessions earn no reward. Closing the page keeps the timer running. Countdown sessions settle by their saved end time; count-up sessions pause on app exit and can be resumed manually.
- **Feature switch:** Settings → Window manager → Focus controls the page and floating-window entries together. Turning it off ends unfinished sessions across accounts and preserves existing creations and successful-session records.

Images remain on the computer and are not uploaded. Focus records and imported images are stored in the local database and are not included in schedule-transfer exports. Some new focus controls currently use Chinese labels.

Choose **正向计时** (Count up) on the Focus page to start at `00:00` without a target duration. **完成并保存** (Finish and save) records the actual timed duration, excluding pauses. If a creation is selected, it adds one brick, plant or puzzle piece. Discarding a session awards nothing. The floating timer supports count-up, pause, resume and finish too.

Task cards can open a linked focus session directly. A record can link multiple tasks and allocate its duration by weight without counting the total more than once. **Focus → History** supports manual entries, editing, splitting, merging, recycling and undo, with labels for automatic, manual and edited records. Creations support renaming, groups, archiving and recycling. Manage recurring goals separately on the **Habits** page.

Hover over a completed brick, plant or puzzle piece, then click to inspect its exact focus session. The record shows start and completion times, timer type and actual focus duration. Add or edit up to 2,000 characters describing what you completed. Records are scoped to the local account; existing creations link to historical sessions, whose notes can be filled in later. Keyboard users can focus a piece and press Enter or Space.

Leaving the page keeps the timer running. Exiting the desktop app pauses count-up timers; resume them manually after restarting. After an unexpected exit, the saved checkpoint is restored in a paused state without counting offline downtime. Pause before putting the computer to sleep. Countdown sessions retain their previous automatic completion behavior. Work descriptions are entered by the user, not inferred automatically.

### 8. Ideas to consider

The fixed right tool rail has a **待考虑事项** (Ideas to consider) button. Write an idea and choose **保存事项** to keep it locally per account, including after restarting. Customize the rail to choose and reorder its functions.

Choose **事项识别并转化** to recognize all saved notes, review titles, dates and recurrence, and confirm conversion into schedules. Supply a date for undated ideas. Unchecked notes and cancelled or failed conversions remain saved. Only successful conversions remove their source notes. Saving, deletion and conversion support Undo. These notes are not included in schedule exports; back up the `data` folder for a complete backup. New controls currently use Chinese labels.

### 9. Local smart reminders

Open Smart reminders to review recent overdue work and the next seven days. Deadlines notify 60 minutes in advance by default; independent plans notify 15 minutes before they start. Completed and deleted items stop notifying. Settings includes configurable lead time, a default 22:00–08:00 quiet period, and a desktop notification test.

Snooze for 15 minutes, one hour, or 24 hours, or dismiss reminders for the current deadline. Rescheduling allows a new reminder. Notifications are grouped and each stage is deduplicated across restarts. Keep DDL running in the tray; reminders cannot run when the app is fully closed or the computer is off. Items overdue by more than seven days remain visible but do not automatically notify.

All reminder rules run locally without an AI API, Tunnel, or internet connection. Windows notification settings can suppress their display. Copy the schedule text manually into ChatGPT for planning advice, then preview suggested new items in DDL's text recognition tool. This is a manual handoff using your own ChatGPT account, not automatic synchronization or a model API request from DDL.

### 10. Desktop floating window

- Display unfinished items, with up to three per page and paging controls.
- See titles, remaining or overdue time, and progress bars. Use `✓` for on-time completion, `!` for late completion, and `×` to delete.
- Drag the title or text area to move the window. Use `＋` to open a separate quick-add window.
- Place it at the left, right, or top edge of the screen to hide it automatically when the pointer leaves. Click the small tab to restore it.
- Right-click to open the main window, Settings, clipboard recognition, or the exit command. The menu closes when you interact with another window.
- Adjust size, opacity, and always-on-top behavior, with live slider previews.

### 11. Microsoft To Do synchronization

After signing in to your Microsoft account in Settings, you can synchronize local items **one way** to Microsoft To Do. The default destination list is `DDL Manager`.

- Run synchronization manually or enable automatic synchronization.
- Send new items, changes, and completion status. Source associations help avoid duplicate uploads.
- View the signed-in account, destination list, and cloud confirmation status. Synchronization does not delete cloud tasks.
- The first synchronization skips previously completed items. Microsoft authorization lasts for the current application session; authorize again after exiting.

This feature requires internet access. Changes made in Microsoft To Do do not synchronize back to DDL Manager. Other features remain available offline.

### 12. Undo, shortcuts, and background operation

- **Undo:** Persist the current account's 30 most recent undoable operations, including schedule imports, across app restarts. Undo stops when later edits or identity conflicts would be overwritten. Focus records and habits have their own undo controls.
- **System tray:** The main window's `X` button hides the app in the Windows tray. The floating window does not occupy the taskbar. Double-click the tray icon to restore the main window, or right-click and choose Show floating window to enable or restore the panel. Choose Exit to close the app completely.
- **Start with Windows:** Enable this in Settings to start in the tray when you sign in to Windows.
- **Single instance:** Launching the app again restores the existing window.
- **Local accounts:** Register, sign in, and switch between accounts.
- **Global shortcuts:** Customize them in Settings.

| Default shortcut | Action |
| --- | --- |
| `Ctrl + Alt + A` | Open the home page to add an item |
| `Ctrl + Alt + C` | Open the calendar |
| `Ctrl + Alt + T` | Open today's items |
| `Ctrl + Alt + D` | Show or hide the main window |
| `Ctrl + Alt + V` | Open the separate clipboard recognition window |

### 13. Appearance and personalization

- The default Pearl theme uses pearl white, ice blue, soft lavender gradients, translucent cards, and subtle motion across the main pages, sign-in screens, quick capture, and floating window. It works offline and respects reduced-motion preferences. Existing users receive the theme once on upgrade; later theme choices are preserved.
- Choose background themes and urgency color modes, including fixed thresholds, dynamic ranges, and a hybrid mode.
- Manage quotes, their visibility, and which page modules are shown.
- Choose Chinese or English interface options.
- Set the floating window's size, opacity, and always-on-top behavior.
- Clean up old temporary cache files while retaining schedules and recognition models.

## Optional: local ChatGPT / Dot bridge (preview)

Enable the optional bridge in Settings to let Dot read, create, reschedule, complete, reopen, and delete local schedules through a custom MCP plugin. Subscribe to schedule changes and due reminders, with undo, retry deduplication, and revision conflict checks. Keep the computer, DDL, and official tunnel client running.

**Plugin installation, Tunnel configuration, and event subscriptions are required. Enabling the setting alone does not connect Dot. Real-account Dot notification delivery has not yet been verified end to end.** See [setup and limitations](DOT_SETUP.md).

## Contact and collaboration

- **Author:** JOEy
- **Email:** [546263151@qq.com](mailto:546263151@qq.com)
- **GitHub:** [J0ey2ou](https://github.com/J0ey2ou)
- **Feedback and bug reports:** [GitHub Issues](https://github.com/J0ey2ou/ddl-manager/issues)

Feedback, feature suggestions, and collaboration on product design, development, and practical uses are welcome.

The current version is **v5.1.2**. This repository provides application releases and usage documentation.
