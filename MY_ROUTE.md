# My route — AI Engineering from Scratch (Rahul)

Personal route built from my placement test (4/31, 2026-12-11; `placement-result.json`).
Calendar: `ai-course-schedule-2h.zip` (per-year .ics import files + schedule.csv).

## Daily slots (Europe/Berlin)

| Days | Morning | Evening / afternoon | Total |
|---|---|---|---|
| Mon–Fri (work 8–5) | 06:30–07:30 | 18:00–19:00 | 2 h |
| Sat–Sun | 09:00–11:00 | 15:00–17:00 | 4 h |

Sessions are ≤60 min. Longer lessons split into `(part k/N)` across consecutive slots — work the parts in order, same day if the slots allow.

## Route order

| Phase | Name | Lessons | Placement | Target done |
|---|---|---|---|---|
| P0 | Setup & Tooling | 13 | 1/2 | 2026-12-17 |
| P1 | Math Foundations | 22 | 1/3 | 2026-12-26 |
| P2 | ML Fundamentals | 21 | 0/3 | 2027-01-05 |
| P3 | Deep Learning Core | 13 | 0/2 | 2027-01-10 |
| P4 | Computer Vision | 28 | 0/1 | 2027-01-23 |
| P5 | NLP: Foundations to Advanced | 29 | 0/2 | 2027-02-04 |
| P6 | Speech & Audio | 17 | 0/1 | 2027-02-11 |
| P7 | Transformers Deep Dive | 16 | 0/2 | 2027-02-17 |
| P8 | Generative AI | 15 | 0/1 | 2027-02-23 |
| P9 | Reinforcement Learning | 12 | 0/1 | 2027-02-28 |
| P10 | LLMs from Scratch | 24 | 0/2 | 2027-03-12 |
| P11 | LLM Engineering | 17 | 2/2 | SKIPPED |
| P12 | Multimodal AI | 25 | 0/1 | 2027-04-06 |
| P13 | Tools & Protocols | 45 | 0/2 | 2027-05-02 |
| P14 | Agent Engineering | 54 | 0/2 | 2027-05-24 |
| P15 | Autonomous Systems | 22 | 0/1 | 2027-06-01 |
| P16 | Multi-Agent & Swarms | 25 | 0/1 | 2027-06-13 |
| P17 | Infrastructure & Production | 29 | 0/1 | 2027-06-25 |
| P18 | Ethics, Safety & Alignment | 30 | 0/1 | 2027-07-06 |
| P19 | Capstone Projects | 85 | — | 2028-03-06 |

## Rules

1. Start at **P0** (2026-12-12). Go in phase order; prerequisites in the course ROADMAP assume it.
2. **P11 is skipped provisionally** (only phase passed, 2/2) — but P10 scored 0/2 and P11 is a prerequisite for P13. Decision point at end of P10 (target 2027-03-12): if P12/P13 feel shaky, do P11 then.
3. Finish a lesson = run its code/outputs, not just read it.
4. **Same day:** tick the lesson in `PROGRESS.md`, update `progress.json` (done, completed_on, current_phase), commit and push to this fork (`rahuloruganti/ai-engineering-from-scratch`, branch `main`).
5. Missed a day? Just continue — the sequence is slot-based, not date-locked. Adjust future .ics if a phase slips by >1 week.

## Environment (this PC)

- Repo: `C:\Users\Rahul\Documents\personal\ai-engineering-from-scratch` (clone of upstream; push target = fork)
- venv: `.venv` (Python 3.12 via uv) — activate: `.venv\Scripts\activate`
- torch 2.11.0+cu128, CUDA verified on RTX 5060 Ti 16 GB
- P0 check: `python phases/00-setup-and-tooling/01-dev-environment/code/verify.py` → 2/2 passed

## First week

- Sat 2026-12-12: P0 lessons 1–4 area (weekend blocks 09:00 + 15:00)
- Weekdays: morning slot = new lesson start, evening slot = finish/code-along.
- P0 target done 2026-12-17, then P1 Math Foundations (placement 1/3 — expect to slow down here).
