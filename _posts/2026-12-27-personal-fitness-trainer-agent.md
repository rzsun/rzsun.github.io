---
layout: post
title: "Building Hybrid Coach: A Personal Fitness Trainer Agent"
---

## Motivation

I wanted a coach for my running and lifting that knows my training history and can answer specific questions:

- Why did I feel tired on today's run?
- What has my weekly training volume looked like over the last few months?
- When should I increase weight on a lift?

Generic training apps only see one slice of the data and can't reason across mileage, lifting, sleep, HRV, weather, and progression together.

## The Problem: Fragmented Data

My training data lived in three separate places:

- **Strava**: runs, pace, heart rate, weekly mileage
- **Apple Health**: sleep, resting HR, HRV, daily steps
- **Spreadsheets**: lifting logs, sets, reps, weight progression

Answering a question like *"why was leg day so hard?"* meant cross-referencing all three manually—checking my lifting sheet, recent mileage in Strava, and daily steps in Apple Health.

![Fragmented training data across spreadsheets, Strava, and Apple Health](/assets/personal-fitness-trainer-agent/fragmented-data.jpg)

With an agent pulling from all of these sources, I get answers grounded in my actual training data without doing the manual lookup.

## Why I Actually Use It

Two things made this stick:

1. **A coach I can talk to that tracks my progress:** I can ask it anything, and it proactively checks in, tracks progress over time, and updates my plan and lifting targets without manual exports.
2. **One place for both runs and lifts:** I stopped using Google Sheets for gym logging and Google Calendar for briefings. Everything now lives in one static web app pinned to my iPhone home screen.

## One Place for Runs and Lifts

The site is generated as static HTML and hosted on GitHub Pages.

### Dashboard & Calendar

Weekly stats at the top and a monthly calendar below. Runs and lifts are color-coded on a 5-tier intensity scale (HR zone for runs, Tiered INOL for lifts). Clicking a session opens its report; clicking a day with a dot opens that day's briefing.

![Training Dashboard with weekly stats and intensity color-coded monthly calendar](/assets/personal-fitness-trainer-agent/dashboard-calendar.png)

### Daily Briefings & Check-Ins

Below the calendar is the **Daily Briefing**: weekly scorecard against the plan, recent run recap, and coaching notes factoring in fatigue, HRV, and the weather forecast.

![Daily Briefing showing weekly scorecard, run recap, and coaching notes](/assets/personal-fitness-trainer-agent/dashboard-briefing.jpg)

At the end of each week, the agent writes a **Coaching Check-In** comparing planned vs. actual volume, benchmarking weather-normalized aerobic efficiency, and setting next week's targets.

![Coaching Check-In with weekly scorecard and weather-normalized session benchmarks](/assets/personal-fitness-trainer-agent/dashboard-checkin.jpg)

### Run Reports

Each run gets a report page with a Leaflet GPS map, splits, Z1–Z5 HR zones, weather-normalized HR, aerobic efficiency, cardiac drift, Relative Effort / TRIMP, and automatic route matching against past runs on the same course.

![Run Reports overview with 7-day, 30-day, and total mileage and weekly bar chart](/assets/personal-fitness-trainer-agent/run-reports-overview.jpg)

![Individual run report showing GPS route map and performance and load metrics](/assets/personal-fitness-trainer-agent/run-report-map-metrics.jpg)

![Individual run report showing mile splits, heart rate zone breakdown, and route comparison](/assets/personal-fitness-trainer-agent/run-report-splits-hr-routes.png)

### Lift Reports & Mobile Lift Logger

Each weekly lifting block has a report showing working sets, total volume, and **Tiered INOL** load broken down by Tier 1 heavy compounds, Tier 2 compounds, and Tier 3 accessories.

![Lift report showing Tiered INOL workout load, working volume, and sets progression table](/assets/personal-fitness-trainer-agent/lift-report.png)

At the gym, I log sets in the **Log Lifts** view on my phone. It loads the current week's targets, lets me check off sets, edit weights/reps/notes, or rename exercises inline, and commits directly to my private GitHub data repo using a fine-grained PAT in `localStorage` (no backend server).

![Mobile-first Log Lifts PWA interface for logging sets and reps at the gym](/assets/personal-fitness-trainer-agent/log-lifts-pwa.png)

### Shoe Rotation

Tracks mileage across active running shoes, auto-assigns a default shoe to new runs, and lets me reassign individual runs from the browser.

![Shoe Rotation Tracker showing active shoes, mileage progress bars, and recent runs](/assets/personal-fitness-trainer-agent/shoe-rotation.png)

## How It Works

The code ([hybrid-coach](https://github.com/rzsun/hybrid-coach)) is separate from my data: Python scripts, agent skills, and runbooks live in the public repo, while my profile, HR zones, logs, plans, and generated site live in a private data repo.

### Data Sources

- **Runs & Weather (HealthFit → Google Drive → Open-Meteo):** Watch runs export as `.fit` files to Google Drive. Sync scripts compute load, decoupling, route matches, weather-normalized HR, and a 7-day run feasibility forecast.
- **Health Metrics (HealthFit → Google Sheets):** Resting HR, HRV, sleep, and weight sync from HealthFit's sheet.
- **Lifting (Log Lifts → GitHub):** Sets, reps, weights, and notes commit directly from the phone UI into the private repo.

### Scheduled Loop

An agent runs three times a day (morning, midday, evening):

1. Syncs new `.fit` runs, weather, health metrics, shoe mileage, and lifting logs.
2. Applies double progression when a lifting week finishes and preps next week's block.
3. Regenerates the dashboard, run/lift reports, shoe tracker, and daily briefing (plus a weekly check-in on Sunday).
4. Uploads the bundle to Google Drive, where GitHub Actions validates it, commits to the private data repo, and redeploys GitHub Pages.
