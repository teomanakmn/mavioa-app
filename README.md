# Mavioa

A paper-notebook-style daily planner for iPhone that brings tasks, flexible habits, a focus timer, and optional Screen Time app rewards onto one calm page.

**[Download on the App Store](https://apps.apple.com/app/id6821178876)** · **[Website](https://mavioa.pages.dev/)** · **[Privacy Policy](https://mavioa.pages.dev/privacy/)** · **[Support](https://mavioa.pages.dev/support/)**

**Source code is currently private.** This repository is a public product showcase reflecting the live App Store release (v1.1).

<p>
  <img src="assets/mavioa-today.jpg" alt="Mavioa Today view showing daily tasks, flexible habits, Screen Time reward status, right-edge notebook index tabs, and a 7-day progress strip. Interface shown in Turkish." width="280">
  &nbsp;&nbsp;
  <img src="assets/mavioa-focus-timer.jpg" alt="Mavioa active Focus Timer showing a countdown ring, keep-screen-awake option, and waiting app reward indicator. Interface shown in Turkish." width="280">
</p>

## Why Mavioa

Daily tasks, recurring habits, focus timers, and Screen Time blockers usually live in separate apps with conflicting tones. Mavioa brings them together on a single calm, paper-notebook page—connecting real progress directly to intentional screen time without guilt-driven nudges.

## Key features

- **Paper-notebook daily planner:** One-off tasks and scheduled habits share a single daily page, paired with a 7-day progress strip (`DayStrip`), right-edge index tabs (`NotebookIndexTabs`), and horizontal day navigation.
- **Flexible habit scheduling:** Repeat on selected weekdays or every *N* days, configure optional end dates, set multi-completion daily targets (e.g., `1/2`, `2/2`), and use **Skip Pass** to take a planned break without breaking a streak.
- **Persistent Focus Timer:** Dedicated countdown sessions for tasks or habits with background persistence, optional keep-screen-awake mode, and completion notifications.
- **Streaks & history:** Per-habit streak counters, target-streak progress rings, and a calendar heatmap view.
- **Optional Screen Time rewards & reusable lock groups:** Tie access to chosen apps via Apple's Screen Time API to completing a task or daily habit target, with reusable reward groups and overlapping multi-condition rule evaluation.
- **Local reminders & carry-over:** Task and habit reminders plus one-tap carry-over for unfinished one-off tasks from yesterday.

## Privacy by design

- **100% local-first:** Tasks, habits, and history stay strictly inside the private on-device app sandbox (`SwiftData`, `groupContainer: .none`).
- **No account or cloud sync:** No sign-in, no iCloud sync, and no external servers.
- **Opaque Screen Time tokens:** Following Apple's `FamilyControls` privacy model, app names and bundle IDs are never stored—only opaque `ApplicationToken` archives evaluated locally on-device.
- **Zero tracking:** No third-party analytics, crash trackers, advertising SDKs, or user tracking.

## Product decisions and tradeoffs

- **Progress-based access instead of punitive locking:** Rather than imposing rigid time penalties, access unlocks when you finish a task or habit you chose yourself, paired with a calm notebook tone and Skip Pass.
- **Full core experience without Screen Time permission:** Screen Time authorization is strictly optional. If skipped or later revoked in iOS Settings, planning, Focus Timer, Skip Pass, and streak history continue working normally; shields clear safely and no data is deleted.
- **Multi-rule evaluation & extension sandbox isolation:** When the same app is linked to multiple active conditions, finishing one task does not lift the shield while another condition remains open. To avoid cross-process database corruption, `SwiftData` is kept out of the App Group; `DeviceActivityMonitorExtension` reads only a lightweight, `flock`-synchronized, integrity-checked policy snapshot.
- **Deliberately out of scope (v1.x):** Cloud sync/accounts, social leaderboards, photo verification, earned-minutes trading, calendar sync, widgets/Live Activities, and subscriptions/paywalls were intentionally excluded to keep the core product focused.

## Built with

- **Core & UI:** Swift, SwiftUI (`@Observable`), lightweight UIKit bridges
- **Persistence & Integrity:** SwiftData (private sandbox with two-phase atomic commit), CryptoKit, Darwin `flock`, CoreData (store migration/recovery layer)
- **Screen Time (3 Targets):** FamilyControls, ManagedSettings, ManagedSettingsUI (`ShieldConfigurationExtension`), DeviceActivity (`DeviceActivityMonitorExtension`)
- **Notifications, Motion & Localization:** UserNotifications, `lottie-ios` (single external SPM dependency for 8 local vector animations), String Catalogs (`.xcstrings`)
- **Testing:** Swift Testing (500+ deterministic unit/integration tests) and XCUITest

## Availability

- **Price:** Completely free — no in-app purchases, subscriptions, or ads.
- **Platform:** iPhone (iOS 17.0+).
- **Languages:** English and Turkish (with live in-app language switching).
- **Links:** [App Store (Global)](https://apps.apple.com/app/id6821178876) · [App Store (TR)](https://apps.apple.com/tr/app/id6821178876) · [Website](https://mavioa.pages.dev/)

## Source availability

Production source code is currently private. This repository contains only this README and approved product visuals; it does not include application source code or build files.
