# HackOn

A platform that runs a hackathon end to end: applications, teams, tracks, submissions, jury scoring with AI review, results and badges.

**START Warsaw x Poland Tech Week Hackathon 2026, Bending Spoons case** · **2nd place**

<img src="docs/organizer-event.png" alt="HackOn event page with sponsor tracks, prizes and the schedule" width="100%">

<sub>Screens from the app running locally in demo mode with synthetic data. Sponsor logos and profile photos are replaced with placeholders.</sub>

## Problem

Hackathons are still run on forms, spreadsheets and chat groups. Organisers lose time on admin, and the jury has dozens of projects to compare in a few hours.

## Solution

- **Organiser:** creates the event and tracks, writes judging criteria with AI help, reviews applications, publishes winners.
- **Participant:** signs up through a widget (GitHub, Google, LinkedIn), forms a team, asks questions per track, submits a project.
- **Jury:** a review queue, scoring against the criteria, projects compared side by side.
- **Achievements:** collectible badges that participants can embed on other sites.

## What makes it different

- **AI review based on evidence.** The AI points to specific parts of the submission behind each score. Gemini or Claude can be switched in a setting.
- **Demo mode without any setup.** No keys or OAuth apps needed: sign-in and AI are simulated, so anyone can try it in a minute.
- **Simple and secure deploy.** A push to main deploys to a VPS through Cloudflare Tunnel, with no open inbound ports.

## Three panels: organiser, participant, jury

### Organiser

| Event overview: what needs attention | Applications with accept / reject |
|---|---|
| <img src="docs/organizer-overview.png" alt="Organiser overview with counters and a to-do list"> | <img src="docs/organizer-applicants.png" alt="List of applicants with status and decision buttons"> |

### Participant

| Track brief with judging criteria and Q&A | Team hub and team finder |
|---|---|
| <img src="docs/participant-track.png" alt="Track page with scoring criteria and questions"> | <img src="docs/participant-team.png" alt="Team page with the current team and teams looking for people"> |

### Jury

<img src="docs/jury-review-workspace.png" alt="Jury workspace: project, AI copilot summary and scoring against the criteria" width="100%">

| Side-by-side comparison | Weighted results across all judges |
|---|---|
| <img src="docs/jury-compare.png" alt="Comparison of two projects"> | <img src="docs/jury-results.png" alt="Results ranking by weighted score"> |

### Results, badges and sign-up

| Public results | Collectible achievement cards |
|---|---|
| <img src="docs/public-results.png" alt="Public results page of a finished hackathon"> | <img src="docs/achievement-cards.png" alt="Two styles of the 1st place achievement card"> |

| Sign in with a role | Sign-up widget to embed on any site |
|---|---|
| <img src="docs/sign-in.png" alt="Sign-in screen with attendee, jury and organiser roles"> | <img src="docs/signup-widget.png" alt="Embeddable event sign-up widget"> |

## Stack

FastAPI · SQLAlchemy · React, Vite, Tailwind, shadcn/ui · Docker Compose · Caddy · Cloudflare Tunnel · GitHub Actions

## My role

Team member: product, frontend fixes and the pitch.
