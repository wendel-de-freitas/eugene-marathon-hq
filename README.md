# Eugene Marathon Training HQ

**A personal training app for the 2027 Eugene Marathon (25 April 2027, goal 3:00–3:05).**

It holds a 22-week plan, pushes each workout to a Garmin watch, shows the morning's recovery numbers next to the day's session, and collects written feedback after every run.

**[Open the share card page](https://eugene-bay.vercel.app)** · **[See the case studies](https://www.wendelfreitas.com/cases)**

![Eugene Marathon Training HQ screens](docs/cover.jpg)

## My role

I'm an e-commerce and growth marketer, not a developer. I own the idea, the flows and the look, and I direct Claude to write the code. That gets a concept from a brief to something people can tap on while it is still cheap to change.

| | |
|---|---|
| **My role** | Product concept, training logic, UX, art direction and copy |
| **How it was built** | I briefed, reviewed and directed. Claude wrote the code |
| **Claude connectors and agents** | Garmin connector and three scheduled Claude tasks |
| **Status** | In daily use. The live app is private because it shows personal training data |

**What this project shows:** A working example of connectors and scheduled agents doing routine work: Claude reads the watch, writes the review and syncs next week's plan.

## Screens

| Today | Plan | Coach | Share card |
|---|---|---|---|
| ![](docs/today.jpg) | ![](docs/plan.jpg) | ![](docs/coach.jpg) | ![](docs/share.jpg) |

## How it runs on Claude

The app page is published as a Claude artifact. It reads live Garmin data through the owner's Garmin connector, so visitors see the plan but not the health numbers. Three scheduled Claude tasks do the routine work:

1. **Morning check** (daily, 4:45am ET): readiness, sleep, HRV, resting heart rate and weather, with a green, amber or red call for the day.
2. **Session feedback** (three times a day): compares the latest run with its target and writes a short review.
3. **Sunday review**: summarises the week, applies the fitness gate to the paces and syncs the next week to Garmin.

## Notes

Personal baseline values (weight, VO2 max, race prediction) are removed from `plan.json` in this repository.

## For developers

File map, URL options, build steps and deploy notes are in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

---

**Wendel de Freitas** · E-commerce Director and growth marketer in Miami. 10+ years scaling DTC brands across the US, Europe, the Middle East and LATAM. I design and direct products like this one and build them with Claude.

[Portfolio](https://www.wendelfreitas.com) · [All case studies](https://www.wendelfreitas.com/cases) · [LinkedIn](https://www.linkedin.com/in/wendel-de-freitas/)
