# Marlow dossier

> My final project for Product School's **Forward Deployed Engineering Certification**. One engagement at Marlow, one file per module, then a final presentation.

Kestrel builds AI agents for banks, insurers, hospitals and utilities, and you are one of its forward deployed engineers. Marlow Commercial Banking is a regional bank whose commercial onboarding desk takes a median of 11 days to build a credit file and get it through compliance. Marlow's head of commercial banking will fund a pilot if that falls to 5 days.

Across six modules you work one case, Marlow, as a forward deployed engineer at Kestrel, inside one repo. In each module's lab you save one file. By the end the repo holds your fit test and kickoff pitch, a map of how the work runs, a system design, a working proof of concept, a staged rollout plan and a handover pack. In Module 6 you turn those pieces into a final presentation and submit it with your repo.

This is a **template repo**. Click **Use this template → Create a new repository**, name it `marlow-dossier`, and keep it Public. Your Pre-Course Intro & Setup page shows how to open it in Claude Code.

The case lives in `marlow/`. Your work lives in the numbered folders. If a file is not saved here, it did not happen.

---

## What you save

| Module | You write | File | What it holds |
|---|---|---|---|
| 1 | Choose the Right Client and Pitch the Plan | `01-fit/fit-test.md`, `01-fit/pitch.md` | Your fit test for the two clients, and your kickoff pitch for Marlow |
| 2 | Discover and Decompose a Workflow | `02-workflow/decomposition.md` | How the work runs today, how you marked each step, and the success agreement for the step you build first |
| 3 | Design a System for the Client’s Environment | `03-access/access-boundary.md` | Who holds each system, the design you propose, and how it did against the checklist |
| 4 | Build AI That Runs on Their Data | `04-build/proof-of-concept.md` | Your prompt for drafting the committee memo, the expected answers and eval grid that test it, and the memo it drafts on Marlow's files |
| 5 | Drive Adoption with a Staged Rollout | `05-rollout/rollout-ladder.md`, `05-rollout/incident-note.md` | The benchmark pre-flight check and the rollout schedule in order, then the incident note from the go-live |
| 6 | Write a Handover Pack the Owner Can Run | `06-handover/handover.md`, then `final-presentation.html` | The pack Marlow's owner runs after you leave, and your final presentation |

## How you save your work

At the end of a lab, click **Copy my work** in the Lab Guide, paste it into Claude Code and press Enter. `CLAUDE.md` tells Claude Code to save the files and commit them. Each numbered folder also has a `LAB.md` with the rules Claude Code follows in that lab.

Module 4 also needs Claude Code's command-line tool, Python 3 or newer, Git and a terminal. The readiness check at the top of the Module 4 Lab Guide checks them for you. The harness runs with `python3 04-build/harness/run.py harbor` and the evals with `python3 04-build/evals/run_evals.py`. Read `04-build/LAB.md` first. The tools the harness calls are in `tools/marlow_adapter.py`, and `tools/PERMISSIONS.md` lists what each may do.

Personas live in `personas/`: Dana in Module 1, Priya in Module 2, and Elena where a lab says so. Each card lists the only files that persona may read.

## The case

Start with `marlow/engagement.md`, then `marlow/cast.md`, then `marlow/shadow/priya-week.md`. In Module 2 you also watch `marlow/shadow/priya-shadow.mp4`, a five-minute screen recording of Priya's week with no sound. What she says aloud appears as text on the video, and a transcript sits beside it. The systems and the policy extracts are the record. Priya's notes and her account of the week are not.

Today in the case is Friday 16 October 2026.
