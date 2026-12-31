---
layout: post
title: "Building a Personal Fitness Trainer Agent"
---

## Motivation

I wanted a personalized coach to help with my running and lifting goals—something that actually knows my training history and can answer specific, day-to-day questions:

- Why did I feel unusually tired on today's run?
- What has my weekly training volume looked like over the last few months?
- When is it time to increase weight on a lift?

Generic training plans and apps don't really solve this. They only see one slice of your data, and they can't reason across everything that affects performance—mileage, lifting sessions, sleep, HRV, weather, and progression over time.

## Why This Was Hard Before Agents

The biggest bottleneck was that all of this data was fragmented across different sources:

- **Strava** for runs, pace, heart rate, and weekly mileage
- **Apple Health** for sleep, resting heart rate, HRV, and daily activity
- **Spreadsheets** for lifting logs, sets, reps, and weight progression

Before AI agents, answering a simple question like *"why was leg day so hard?"* meant manually cross-referencing multiple apps and tabs—checking my lifting spreadsheet, looking at recent mileage in Strava, and checking daily steps in Apple Health to realize I had both a long run and a huge spike in weekly steps right before squatting.

![Fragmented training data across spreadsheets, Strava, and Apple Health](/assets/personal-fitness-trainer-agent/fragmented-data.jpg)

It was tedious enough that I rarely did it consistently. With an agent that can pull from all of these sources and reason over them together, I can finally get answers grounded in my actual training data—without doing the data wrangling myself.

## What Makes It Actually Useful

After iterating on this for a while, two things turned it from a neat experiment into something I use every day:

1. **Zero-touch syncing and proactive coaching:** I don't export files, copy numbers between apps, or remember to ask for a check-in. Everything syncs automatically in the background, and the coach updates my plan, briefings, and lifting targets on a schedule.
2. **A standalone web frontend:** Chat is great for ad-hoc questions, and Google Calendar/Sheets are handy in specific moments, but for reviewing a week of training or digging into a run, nothing beats a dedicated dashboard.

## The Standalone Frontend

Everything the agent syncs and writes is compiled into a self-contained static site (generated with zero external Python dependencies) and published to GitHub Pages. It's the main place I go to see where my week stands.

### Training Dashboard & Calendar

The landing page gives a quick snapshot of the week—mileage, recent runs, latest briefing, and latest check-in—above an interactive monthly calendar. Clicking any run opens its full report; clicking a day with a dot pulls up that day's archived coaching briefing.

![Training Dashboard with weekly stats and interactive monthly calendar](/assets/personal-fitness-trainer-agent/dashboard-calendar.jpg)
###### The main dashboard: weekly volume at the top, runs and lifts on the calendar, and dots marking archived daily briefings.

### Daily Briefings & Coaching Check-Ins

Right below the calendar is the **Daily Briefing**: a weekly scorecard against my active training plan, a recap of completed runs with key metrics, and short coaching notes that factor in recent fatigue, HRV, and the upcoming weather forecast.

![Daily Briefing showing weekly scorecard, run recap, and coaching notes](/assets/personal-fitness-trainer-agent/dashboard-briefing.jpg)
###### Daily Briefing: planned vs. completed blocks, per-run metrics, and concrete sequencing advice for the rest of the week.

At the end of each week (or whenever I trigger one), the agent writes a deeper **Coaching Check-In** comparing planned vs. actual volume, benchmarking weather-normalized aerobic efficiency, and rolling over targets for the next week.

![Coaching Check-In with weekly scorecard and weather-normalized session benchmarks](/assets/personal-fitness-trainer-agent/dashboard-checkin.jpg)
###### Weekly Coaching Check-In: structured review of the week's sessions, weather-normalized HR, and aerobic efficiency.

### Run Reports

Each run gets its own report page alongside a weekly mileage overview. The goal was to keep the parts of Strava I actually care about—route map, splits, HR zones—while adding the coaching metrics I used to compute by hand: weather-normalized HR, aerobic efficiency, decoupling (cardiac drift), Relative Effort / TRIMP, and automatic route comparison against previous runs on the same course.

![Run Reports overview with 7-day, 30-day, and total mileage and weekly bar chart](/assets/personal-fitness-trainer-agent/run-reports-overview.jpg)

![Individual run report showing GPS route map and performance and load metrics](/assets/personal-fitness-trainer-agent/run-report-map-metrics.jpg)

![Individual run report showing mile splits, heart rate zone breakdown, and route comparison](/assets/personal-fitness-trainer-agent/run-report-splits-hr-routes.png)
###### Run reports: weekly mileage trends, interactive Leaflet GPS map, load/drift metrics, splits, HR zones, and automatic route matching.

## Zero-Touch Syncing & Proactive Coaching

Under the hood, the framework ([training-coach](https://github.com/rzsun/training-coach)) is split cleanly from my personal data: generic Python scripts, agent skills, and automation runbooks live in the public repo, while my profile, HR zones, logs, plans, and generated site live in a separate private data repo.

### Automatic Data Ingestion

- **Runs & Weather (HealthFit → Google Drive → Open-Meteo):** Runs recorded on my watch export automatically as `.fit` files to Google Drive via HealthFit. A sync script pulls new activities, computes Relative Effort, TRIMP, aerobic decoupling, and route matches, and fetches historical weather from Open-Meteo to compute a heat/humidity-normalized HR and aerobic efficiency score—plus a 7-day run feasibility forecast.
- **Health Metrics (HealthFit → Google Sheets):** Resting HR, HRV, sleep, and weight sync from HealthFit's Health Metrics sheet so the coach can spot fatigue trends alongside training load.
- **Lifting (Google Sheets):** A sync script reads my lifting sheet and tracks whether the current week is in progress, ready to roll over to next week's block, or skipped.

### Scheduled Remote Loop

A scheduled remote agent runs three times a day (morning, midday, and evening) with no manual intervention:

1. Pulls the latest repos and syncs new `.fit` runs, weather, health metrics, and lifting logs.
2. Applies double progression to the lifting sheet when a week finishes—bumping weight and resetting reps when I hit the top of the range cleanly, or holding if my notes mention form breakdown.
3. Regenerates the static web dashboard, run reports, and lift reports, and updates today's coaching briefing (plus a full weekly check-in on Sunday evenings).
4. Bundles the generated data and HTML reports to Google Drive, where a GitHub Actions workflow picks them up, validates the archive, and commits them to the private data repo to redeploy GitHub Pages.

The result is that I just go for a run or log my sets, and a few hours later the dashboard, route comparisons, weekly scorecard, and coaching notes are all updated automatically. Whenever I want to dig deeper or adjust my plan, I can open a chat with the coach from anywhere and all of my latest context is already there.

## Secondary Frontends: Sheets & Calendar

Even with the standalone web dashboard as the main view, keeping Google Sheets and Google Calendar in the loop still pays off in two specific places:

- **Google Sheets for logging at the gym:** A spreadsheet is still the fastest mobile UI for logging sets and reps between rests. I designed mine to be phone-friendly—one row per set, newest week at the top, with targets, coaching cues, and a notes column—and the agent automatically prepends next week's block without ever overwriting what I logged.
- **Google Calendar for a quick glance:** The daily briefing also syncs to a dedicated `Training Coach` all-day calendar event, so I can see what's left for the week right next to my normal schedule.

![Auto-prepped lifting sheet and daily Google Calendar coaching briefing](/assets/personal-fitness-trainer-agent/coach-in-action.png)
###### Secondary frontends: the auto-prepped mobile lifting sheet on the left (still great for gym logging) and the daily Google Calendar briefing on the right.
