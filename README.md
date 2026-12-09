# Ride.Tide.Stride

Team fitness challenges for friends, fed by Strava.

[App Store](https://apps.apple.com/us/app/ride-tide-stride/id6468181824) · [Google Play](https://play.google.com/store/apps/details?id=com.tpiro.ride_tide_stride) · [Full write-up on tpiro.dev](https://tpiro.dev/rts)

> This repository is a description of the app. The source is private.

<p>
  <img src="https://tpiro.dev/assets/rts/rts-2026-dashboard.jpg" width="200" alt="The dashboard" />
  <img src="https://tpiro.dev/assets/rts/rts-2026-journey.jpg" width="200" alt="A group journey" />
  <img src="https://tpiro.dev/assets/rts/rts-2026-leaderboard.jpg" width="200" alt="The monthly leaderboard" />
  <img src="https://tpiro.dev/assets/rts/rts-2026-you.jpg" width="200" alt="The athlete card" />
</p>

## What it does

I run trails, and I wanted friendly competition to make exercise more fun for my friends and me. Your Strava activities come in on their own and count toward a monthly leaderboard, a shared journey and whatever challenge the group has running.

It is the app I have worked on longest, and the one where I try things first. The Arcade holds ten kinds of challenge, from a co-op boss fight to a race against a team of AI rivals.

## What's interesting in the code

- **Rivals with a temper.** In AI Rivals your team races a team of computer opponents. Each of the seven personalities has its own settings: how often it trains, how much its days vary, how fast it gets angry and calms down, and how often it taunts. They train on the server every hour.
- **Three models over three years.** The taunts started on GPT-3.5 in 2024, moved to Grok in 2025 and to Claude in 2026. Every AI call now runs in a Cloud Function, so no key ships in the app.
- **Calories that don't trust one number.** A ride with a power meter keeps Strava's figure. A run with power is worked out from watts and time. Everything else gets an estimate from the type of activity, adjusted for climbing and effort.
- **One ride, counted once.** The same workout can arrive from Strava and from the phone's health data, with different labels and slightly different times. Two activities are compared by how much their clock times overlap. Over 60% in the same kind of sport is treated as one activity. Between 20% and 60% is imported but flagged, so a doubtful case is never silently merged or doubled.

## Built with

| | |
|---|---|
| App | Flutter with Riverpod |
| Backend | Firebase: Firestore, Auth, Messaging and 34 Cloud Functions on Node 22 |
| Data | Strava (OAuth and webhook), Apple Health and Health Connect, manual entry |
| AI | Claude, called server-side. Earlier versions used GPT-3.5, then Grok. |
| Tests | About 1,150 in the app and about 140 on the server |
| History | 943 commits since September 2023, version 6.4 |

## Contact

I'm happy to walk through the code on a call. [tpiro.dev](https://tpiro.dev)
