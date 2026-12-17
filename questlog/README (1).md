# Questlog

A simple daily to-do app that runs in your browser on a phone or laptop. Nothing to install, no account, and no AI.

## How it works

1. **Dump:** type a task in the box at the top and hit enter. It lands in your **Inbox**, and the Inbox gives a little wave.
2. **Plan:** move tasks from the Inbox to **Today** (up to 10), or line them up for **Tomorrow**. Tomorrow's tasks move into Today on their own the next morning.
3. **Do:** tick a task off and it moves to **Done**, with a full-screen celebration.

## Features

- **Fix a typo:** press and hold a task (or double-click it on a laptop) to edit it. Enter or tapping away saves, and Esc cancels.
- **Move tasks around** at any time: Today ↓ Tomorrow, Tomorrow ↑ Today or ↓ Inbox. Tap a task for more options.
- **Swipe an Inbox task left** to delete it, with undo.
- **Rollover:** unfinished tasks roll over to the next day, and a task that rolls over 3+ days gets flagged.
- **Done** shows how many tasks you finished today and this week. Tap it to see your full history, grouped by week and day, with your best day.
- **Clear done** button, which asks you to confirm first.

## Themes

Switch themes with the bar at the bottom of the screen. Each one has its own celebration when you finish a task:

| Theme | Look | When you finish a task |
|---|---|---|
| Magma | Dark with lava orange | A wave of lava washes down the screen, with sparks |
| Forest | Light green | Butterflies flutter across the screen |
| Ocean | Deep blue | A wave of water washes down the screen, with glints |
| Night | Silvery black and white | A burst of twinkling stars |
| Seasonal | Changes with the date | Confetti |

**Seasonal** picks its colors from today's date and has a gentle animation in the background:

- Winter (Dec to Feb): midnight blue with falling snow
- Spring (Mar to May): soft green and pink with drifting petals
- Summer (Jun to Aug): dusky green with fireflies
- Fall (Sep to Nov): warm cream and rust with falling leaves

When you finish the last task in Today, you get a bigger celebration and an "All quests complete ✨" card that stays until you tap.

If your phone is set to reduce motion, the animations are turned off.

## Add it to your phone

1. Open the site link in **Safari** (iPhone) or **Chrome** (Android).
2. iPhone: tap **Share → Add to Home Screen**. Android: tap **⋮ → Add to Home screen** (or **Install app**).

It then opens from its own book-and-quill icon like a regular app.

**Note for iPhone:** the home-screen app keeps its own saved tasks, separate from Safari. Deleting the home-screen icon erases the tasks saved in it.

## Your data

Tasks are saved in your own browser on your device. They aren't sent anywhere, and nobody else can see them. Each device keeps its own list, and clearing your browser data erases it.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name and icon for Android |
| `apple-touch-icon.png` | Home-screen icon for iPhone |
| `icon-192.png`, `icon-512.png` | Home-screen icons for Android |
| `favicon-32.png` | Browser tab icon |

## Updating

Replace `index.html` in this repository with the new version, and keep the other files next to it. The site refreshes within a minute or two, and saved tasks are kept. Don't rename the repository, because that changes the site link.

## Going back to an older version

Every upload is saved in the repository's history, so you can undo a change:

1. On GitHub, open `index.html` and click **History**.
2. Click the older version you want, then **⋯ → View file**, then the **Raw** button, and save that file.
3. Upload it as `index.html` again.
