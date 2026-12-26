<p align="center">
  <img src="media/logo.png" width="96" alt="">
</p>

<h1 align="center">HealthMemory</h1>

<p align="center">
  An Android app that keeps a family's health records, medicines and measurements in one private place.
</p>

<p align="center">
  <a href="https://health-memory.org"><b>Website and download</b></a> ·
  <a href="#my-part"><b>Film: how it was built</b></a> ·
  <a href="docs/architecture.md"><b>How it works</b></a>
</p>

<p align="center">
  <img src="media/demo.webp" width="100%" alt="Short film of the app: welcome pages, family, documents, medicines, charts and Arabic">
</p>
<p align="center">
  <sub>A tour of the app. <a href="media/demo.mp4?raw=true">Download the video</a></sub>
</p>

> This repository presents the project. The source code belongs to a client and is private.

## The app

| Part | What it does |
|---|---|
| **Family** | One account keeps separate records for each person. Tapping a person changes the whole page to theirs |
| **Documents** | Photograph or import prescriptions, results and scans, then search or filter them. Scans made offline upload later |
| **Medicines** | Schedules by day and time, reminders that ring with the phone locked, and a history of what was taken or skipped |
| **Measurements** | Six types, with charts by week, month and year, and personal warning limits |
| **Women's health** | Periods, predictions and pregnancy |
| **Languages** | English, French, Spanish, Russian, and Arabic laid out from right to left |

<p align="center">
  <img src="media/home.webp" width="32%" alt="Home page with the family and their measurements">
  <img src="media/documents.webp" width="32%" alt="Medical documents">
  <img src="media/medications.webp" width="32%" alt="Today's medicines">
</p>
<p align="center">
  <img src="media/blood-pressure.webp" width="32%" alt="Blood pressure chart">
  <img src="media/womens-health.webp" width="32%" alt="Cycle page">
  <img src="media/home-ar.webp" width="32%" alt="Home page in Arabic, from right to left">
</p>

## My part

The app was built by a team of two for a client. I was responsible for the backend: the database and its access rules, sign-in, file storage and server functions. I also took the app to release: security testing, the production setup, the signed Android build and the website.

<p align="center">
  <img src="media/how-it-was-built.webp" width="100%" alt="Film: the problem, the app, what I built, how it works, and the tests">
</p>
<p align="center">
  <sub>The project in 78 seconds: the problem, the app, what I built and how. <a href="media/how-it-was-built.mp4?raw=true">Download in Full HD</a></sub>
</p>

## What was hard, and how it was solved

**Health data must never reach the wrong person.** Every table has row level security, so the database itself refuses other people's rows, even if the app has a bug. Files sit in private storage. A link to a file works once, for one minute, for its signed-in owner only.

**A file is not what its name says.** The server reads the first bytes and the size of every upload before a document can point to it. A renamed or oversized file is refused.

**People scan documents where there is no signal.** Scans wait on the phone in a queue tied to the account. Each one has an identifier made on the phone, so sending it twice never creates a copy.

**Reminders have to ring.** Android phones stop apps in the background, and some brands do it aggressively. Reminders are planned on the phone itself, survive a restart, follow the local time zone, and the app explains the phone setting that would silence them.

**A design with a character of its own.** The pages are a paper pop-up book, drawn in code instead of stored as pictures. They stay sharp on every screen, and pages turn with the finger.

## Tested

- **638** automated tests of the app
- **218** checks of the rules inside the database
- **32** attack tests, where one invented user tries to reach another's data through the API
- Tested by hand on a real phone, with offline use, large text and landscape

## Built with

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?logo=deno&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

Flutter with Riverpod and go_router · Supabase (PostgreSQL, Auth, Edge Functions) · Cloudflare R2 and Workers · Resend · Firebase Crashlytics

---

<sub>All people and records in the pictures and films are invented. HealthMemory organizes information and does not replace a doctor. Name, design and pictures: all rights reserved.</sub>
