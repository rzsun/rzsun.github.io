---
layout: post
title: "Building a Personal Fitness Trainer Agent"
---

## Motivation

I wanted a personalized coach to help with my running and lifting goals—something that actually knows my training history and can answer specific, day-to-day questions:

- Why did I feel unusually tired on today's run?
- What has my weekly training volume looked like over the last few months?
- When is it time to increase weight on a lift?

Generic training plans and apps don't really solve this. They only see one slice of your data, and they can't reason across everything that affects performance—mileage, lifting sessions, sleep, recovery, and progression over time.

## Why This Was Hard Before Agents

The biggest bottleneck was that all of this data was fragmented across different sources:

- **Strava** for runs, pace, heart rate, and weekly mileage
- **Apple Health** for sleep, resting heart rate, and daily activity
- **Spreadsheets** for lifting logs, sets, reps, and weight progression

Before AI agents, answering a simple question like *"why was leg day so hard?"* meant manually cross-referencing multiple apps and tabs—checking my lifting spreadsheet, looking at recent mileage in Strava, and checking daily steps in Apple Health to realize I had both a long run and a huge spike in weekly steps right before squatting.

![Fragmented training data across spreadsheets, Strava, and Apple Health](/assets/personal-fitness-trainer-agent/fragmented-data.png)
###### Answering why leg day felt harder than usual meant cross-referencing multiple apps—my lifting spreadsheet, Strava, and Apple Health.

It was tedious enough that I rarely did it consistently. With an agent that can pull from all of these sources and reason over them together, I can finally ask questions in plain language and get answers grounded in my actual training data.

## How It Should Work

- **Minimal manual input:** The system should require as few manual touches as possible—otherwise I won't stick with it.
- **Automatic data ingestion:** The agent automatically fetches my training data from its sources rather than relying on manual exports or copy-pasting.
- **Proactive planning:** Instead of waiting for me to ask, the agent proactively builds and adjusts my training plan based on recent workouts and goals.
- **Daily coaching:** Regular, bite-sized check-ins and guidance tailored to how my week is actually going.

## Implementation

The whole system lives in a single Git repository backed by Google Workspace (Drive, Sheets, and Calendar), a few lightweight Python scripts, and a set of agent skills. Personal context—my profile, heart rate zones, active training plan, workout logs, and daily briefings—is kept separate from the generic scripts and coaching instructions.

### Automatic Data Ingestion

- **Running (HealthFit → Google Drive → Open-Meteo):** Runs recorded on my watch automatically export to Google Drive via HealthFit. A sync script pulls in new workouts, updates weekly mileage summaries, and fetches historical weather from Open-Meteo to compute a weather- and drift-normalized heart rate and aerobic efficiency score—making it much easier to compare fitness across seasons and conditions.
- **Lifting (Google Sheets):** Rather than abandoning spreadsheets, I redesigned mine to be mobile-friendly for logging on my phone at the gym: one row per set, newest week at the top, with space for targets, actual reps, coaching cues, and quick notes. A sync script reads the sheet and determines whether the current week is still in progress, ready for next week's block, or needs to be marked skipped.

### Agent Skills & Proactive Coaching

Instead of one giant prompt, the agent's responsibilities are split into three focused workflows:

- **Strength progression:** When a lifting week wraps up, the agent automatically prepends the next week's block at the top of the Google Sheet with concise coaching cues. It applies double progression—bumping weight and resetting reps when I hit the top of the range cleanly, or holding if my notes mention form breakdown—without ever overwriting anything I've logged.
- **Daily calendar briefing:** Updates an all-day `🏃 Training Coach` event on a dedicated Google Calendar with a weekly scorecard against my active plan, a short recap of recent runs and lifts, coaching notes (including late-week triage if I still have key sessions open and need to combine or adjust them), and quick links to the lifting sheet and chat.
- **Coaching check-ins:** Handles both periodic check-ins (benchmarking aerobic efficiency, weekly volume, heart rate zones, and strength consistency) and deeper ad-hoc questions like *"am I actually overtraining, or am I just lifting too close to failure before my hard runs?"*

To keep things safe, the agent has strict scope guardrails so it only touches the specific Drive folder, Sheet, and Calendar configured for training.

### Zero-Touch Daily Loop

Everything is tied together by a scheduled automation that runs three times a day (6 AM, 12 PM, and 8 PM):

1. Pull the latest state and sync any new runs and weather data.
2. Sync the lifting sheet and auto-prep next week's block if needed.
3. Update today's Google Calendar briefing and archive a copy.
4. Commit and push any updated logs back to Git.

The result is that I almost never have to manually export files, copy numbers between apps, or build next week's spreadsheet. I just run, log my sets in the sheet, and glance at my calendar—and whenever I want to dig deeper, I can talk to the coach from anywhere using Antigravity with a remote agent, with all of my latest data already up to date.

![Auto-prepped lifting sheet and daily Google Calendar coaching briefing](/assets/personal-fitness-trainer-agent/coach-in-action.png)
###### What it looks like day to day: the auto-prepped mobile lifting sheet on the left, and the daily Google Calendar coaching briefing on the right.

## Next Steps

- **Sleep integration:** Pulling in sleep and recovery metrics (e.g., from Apple Health) so the agent can factor sleep quality directly into daily coaching notes and better explain unexpected fatigue on runs or lifts.
