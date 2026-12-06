# HackOn

A platform that runs a hackathon end to end: applications, teams, tracks, submissions, jury scoring with AI review, results and badges.

**START Warsaw x Poland Tech Week Hackathon 2026, Bending Spoons case** · **2nd place**

<img src="docs/jury-review.png" alt="HackOn jury workspace: project, AI copilot summary and scoring against the criteria" width="100%">

<sub>The jury workspace, running in demo mode.</sub>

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

## Stack

FastAPI · SQLAlchemy · React, Vite, Tailwind, shadcn/ui · Docker Compose · Caddy · Cloudflare Tunnel · GitHub Actions

## My role

Team member: product, frontend fixes and the pitch.
