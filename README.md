# Mavioa

A paper-notebook daily planner for iPhone that brings tasks, flexible habits, a focus timer, and optional Screen Time app rewards onto one calm page.

**[Download on the App Store](https://apps.apple.com/app/id6821178876)** · **[Website](https://mavioa.pages.dev/)** · **[Privacy Policy](https://mavioa.pages.dev/privacy/)** · **[Support](https://mavioa.pages.dev/support/)**

> Public product showcase for the live App Store release (**v1.1**). Production source code is currently private.

<p>
  <img src="assets/mavioa-today.jpg" alt="Mavioa Today view showing daily tasks, flexible habits, Screen Time reward status, notebook index tabs, and a 7-day progress strip. Interface shown in Turkish." width="280">
  &nbsp;&nbsp;
  <img src="assets/mavioa-focus-timer.jpg" alt="Mavioa active Focus Timer showing a countdown ring, keep-screen-awake option, and waiting app reward indicator. Interface shown in Turkish." width="280">
</p>

## Why Mavioa

Tasks, habits, focus timers, and Screen Time blockers usually live in separate apps with competing tones. Mavioa combines them on a single paper-notebook page—tying optional app access directly to completing work you chose yourself, without guilt-driven nudges.

## Key features

- **Single-page notebook planner:** One-off tasks and scheduled habits share today's page, backed by a 7-day progress strip, side index tabs, and horizontal day navigation.
- **Flexible habit scheduling:** Repeat on selected weekdays or every *N* days, set multi-completion daily targets (`1/2`, `2/2`), and use **Skip Pass** to take a planned break without breaking a streak.
- **Persistent Focus Timer:** Dedicated countdown sessions with background persistence, optional keep-screen-awake mode, and completion notifications.
- **Streaks & calendar history:** Per-habit streaks, target-streak progress rings, and a heatmap history view.
- **Optional Screen Time rewards:** Link access to selected apps via Apple's Screen Time API to finishing a task or daily habit target, with reusable lock groups and multi-condition rule evaluation.
- **Local reminders & carry-over:** Local notifications plus one-tap carry-over for unfinished one-off tasks from yesterday.

## Engineering highlights

### 1. Overlapping Screen Time conditions

When the same restricted app is linked to multiple active conditions, finishing one item must not unlock the app while another condition remains open:

| Task A (locks App X) | Habit B (locks App X) | Expected App X access |
| --- | --- | --- |
| Incomplete | Incomplete | Restricted |
| Complete | Incomplete | Restricted |
| Incomplete | Complete | Restricted |
| Complete | Complete | Available |

> Want to see a standalone Swift 6 implementation of this overlapping-rule model? See [`RewardPolicy`](https://github.com/teomanakmn/RewardPolicy) — an independent, dependency-free Swift package with Swift Testing (no private Mavioa source or Screen Time entitlements).

### 2. Extension sandbox isolation

To avoid cross-process database corruption, `SwiftData` stays strictly inside the private app container (`groupContainer: .none`) and is never placed in an App Group. Instead, the planner evaluates reward rules and writes a lightweight, `flock`-synchronized, integrity-checked policy snapshot for the Screen Time extensions:

```mermaid
flowchart LR
    UI["SwiftUI Planner<br/>(@Observable)"] --> DB["Private SwiftData Store<br/>(two-phase atomic commit)"]
    UI --> EVAL["Reward Policy Evaluator"]
    EVAL --> SNAP["Shared Policy Snapshot<br/>(flock + CryptoKit integrity)"]
    SNAP --> EXT["DeviceActivityMonitor &<br/>ShieldConfiguration Extensions"]
    EXT --> ST["ManagedSettings / Screen Time"]
```

### 3. Graceful degradation without permission

Screen Time authorization is optional. If skipped—or later revoked in iOS Settings—planning, Focus Timer, Skip Pass, and streak history continue working normally; shields clear safely and no data is deleted.

<details>
<summary>Verification summary (v1.1 · Build 19)</summary>

| Area | Verification method |
| --- | --- |
| Overlapping reward rules & state transitions | Swift Testing (500+ deterministic unit/integration tests) |
| Permission skip, revocation & shield clearing | Physical-device verification (iPhone, iOS 17+) |
| Background Focus Timer & day-boundary habits | Automated lifecycle/calendar tests + XCUITest |

*Private release evidence summarized for public showcase; production source and raw logs remain private.*

</details>

## Privacy & scope

- **100% local-first:** No accounts, no cloud sync, no external servers, and zero analytics, crash trackers, or ads.
- **Opaque Screen Time tokens:** Following Apple's `FamilyControls` model, app names and bundle IDs are never stored—only opaque `ApplicationToken` archives evaluated locally.
- **Focused v1.x scope:** Cloud sync, social features, widgets/Live Activities, and paywalls were intentionally left out of v1.x to keep the core daily workflow calm and self-contained.

## Built with

Swift · SwiftUI (`@Observable`) · SwiftData · CryptoKit · Darwin `flock` · FamilyControls · ManagedSettings / ManagedSettingsUI · DeviceActivity · UserNotifications · `lottie-ios` · String Catalogs (`.xcstrings`) · Swift Testing & XCUITest

## Availability

Completely free (no in-app purchases, subscriptions, or ads) for **iPhone (iOS 17.0+)** in **English** and **Turkish** (with live in-app language switching).

[App Store (Global)](https://apps.apple.com/app/id6821178876) · [App Store (TR)](https://apps.apple.com/tr/app/id6821178876) · [Website](https://mavioa.pages.dev/)
