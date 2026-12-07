<div align="center">

# AI for Software Engineering & Quality

**Participant materials for a hands-on workshop on building correct, tested software with AI coding agents**

![Format](https://img.shields.io/badge/format-live%20online%20workshop-0F2A43)
![Duration](https://img.shields.io/badge/duration-4%20hours-148F8A)
![Tools](https://img.shields.io/badge/tools-Cursor%20%7C%20Claude%20Code-D9821E)
![Materials](https://img.shields.io/badge/materials-8%20PDFs-5B6B7A)
![Practice repo](https://img.shields.io/badge/practice%20repo-mobilitypay--api-1F2933)

</div>

---

## About the workshop

This is a practical, four-hour workshop for working software engineers. You spend the whole session on one small payments API, the **MobilityPay API**, and take a single feature through the full engineering cycle with an AI coding agent. You understand the code, write a spec, build with tests first, debug from evidence, refactor safely, and review the change before it ships.

The goal is not to type less. The goal is to deliver correct, tested code faster, and to know when not to trust the AI.

**Cursor** is the main tool. **Claude Code** is an optional second tool for independent reviews. Every exercise works in Cursor alone.

## Repositories

| Repository | What it holds |
|---|---|
| **This repository** | The participant materials as PDFs (see [Materials](#materials)) |
| [**datatweets/mobilitypay-api**](https://github.com/datatweets/mobilitypay-api) | The practice code you work on all day: a synthetic Node.js payments API with save-point tags, 12 AI skills, playbooks, spec templates and a quality gate |

The [`mobilitypay-api/`](mobilitypay-api) folder here is a link to the practice repository. Clone the practice repository directly, as shown below, so you get all of its save points.

## What you will be able to do

- **Explore** unfamiliar code with an AI, and check every claim against the source.
- **Specify** a feature as testable acceptance criteria before any code is written.
- **Plan** the work in small, reviewable steps, and decide how much freedom the agent gets.
- **Build** test-first, one step at a time, reading every diff before you accept it.
- **Debug** from hypotheses and evidence, proving the cause with a failing test before fixing it.
- **Refactor** without changing behavior, protected by characterization tests and a before-and-after comparison.
- **Review and secure** AI-written changes: prove each finding, separate real issues from false positives, and turn repeated catches into automatic gates.

## Materials

All materials are in the [`materials/`](materials/) folder. The numbers give a suggested reading order.

| # | Document | What it contains | When to use it |
|:-:|---|---|---|
| 00 | [**Pre-Session Checklist**](materials/00_Pre-Session_Checklist.pdf) | Tool setup, a clone-and-test smoke check, and what to send the organiser | **Before the workshop** (about 10 minutes) |
| 01 | [**Participant Workbook**](materials/01_Participant_Workbook.pdf) | Eight modules with goals, the Cursor mode for each task, business impact, timed tasks, checklists and check-ins, plus a quick-reference card | **During the workshop**: your main guide |
| 02 | [**Cursor & Claude Code Walkthrough**](materials/02_Cursor_and_Claude_Code_Walkthrough.pdf) | Annotated screenshots of every key step, so you know what to expect on screen | During the workshop, next to the workbook |
| 03 | [**Prompt Template Pack**](materials/03_Prompt_Template_Pack.pdf) | 12 tested prompt templates for everyday engineering tasks, each with its Cursor mode, why it is worded that way, and a "check after" step | Module 8 and your daily work |
| 04 | [**Playbooks**](materials/04_Playbooks.pdf) | A working agreement, seven step-by-step guides and a 13-item verification checklist | **After the workshop**, to apply the method to your own projects |
| 05 | [**Fallback Diffs**](materials/05_Fallback_Diffs.pdf) | Every reference change between save points, with review questions | If you cannot run code, fall behind, or want to compare your solution |
| 06 | [**Bonus Module 9: AI in the Pipeline**](materials/06_Bonus_Module_9_AI_in_the_Pipeline.pdf) | Claude Code in CI/CD: AI review, failure explanation, PR quality check, release notes and hooks, in 20 annotated steps | **Optional follow-up** (45 minutes) |
| 07 | [**Workshop Slides**](materials/07_Workshop_Slides.pdf) | The slides shown in the session, without the exercise answers, plus an appendix of reference slides | To follow along live, or to revisit a module later |

## Before the workshop

1. Work through the **[Pre-Session Checklist](materials/00_Pre-Session_Checklist.pdf)**. It takes about 10 minutes.
2. Install **Cursor**, **Git** and **Node.js 20 or newer**. Claude Code is optional.
3. Clone the [practice repository](https://github.com/datatweets/mobilitypay-api) and run the tests. You should see **25 passing tests**.

   ```bash
   git clone https://github.com/datatweets/mobilitypay-api.git mobilitypay-api
   cd mobilitypay-api
   npm install
   npm test
   ```
4. Skim the first section of the **[Participant Workbook](materials/01_Participant_Workbook.pdf)** ("Start here").

> [!IMPORTANT]
> The practice repository contains **synthetic data only**. Never put secrets, customer data or company code into a prompt, and use only AI tools and accounts your company has approved.

## The day at a glance

| Time | Module | Focus |
|:-:|---|---|
| 0:00 | **1.** Context, guardrails and roles | How you and the AI work together, and how you judge its work |
| 0:12 | **2.** Codebase exploration | Understand unfamiliar code and verify what the AI tells you |
| 0:33 | **3.** Spec-driven planning | Turn a ticket into a testable spec, then into a reviewed plan |
| 1:08 | **4.** Feature development | Build the feature from the spec, tests first, in small steps |
| 1:53 | *Break* | |
| 2:08 | **5.** Debugging | Find a root cause from evidence and prove it with a failing test |
| 2:38 | **6.** Refactoring | Improve the structure without changing the behavior |
| 3:03 | **7.** Verification and review | Decide whether the changes are safe to merge |
| 3:31 | **8.** Consolidation and template lab | Build your own toolkit for Monday |
| *Bonus* | **9.** AI in the pipeline (45 min, optional) | Claude Code in CI/CD: review, failure explanations, release notes and hooks |

## Save points

The [practice repository](https://github.com/datatweets/mobilitypay-api) uses git tags as shared save points. Everyone returns to the same code at key moments, so the bug, the refactor and the security findings look the same for every participant. If you fall behind, move to the next save point and carry on.

| Tag | State | Tests | Used in |
|---|---|:-:|---|
| `start` | Starting code | 25 | Modules 1 to 3 |
| `m3-spec` | Agreed refund spec added | 25 | Module 4 |
| `m4-feature` | Refund feature complete | 37 | Module 5 |
| `m5-bugfix` | Rounding bug fixed | 40 | Module 6 |
| `m6-refactor` | Payment logic restructured | 47 | Module 7 |
| `m7-security` | Security issues fixed | 52 | Reference end state |
| `m9-pipeline` | Bonus: Claude Code in CI/CD, release notes and hooks | 52 | Bonus Module 9 |

```bash
git checkout -b my-branch <tag>   # start a local branch from a save point
git diff <tag-a> <tag-b>          # compare two save points
```

## Ground rules

1. **Synthetic data only.** No secrets, customer data or company code in prompts.
2. **You own every line.** Read the diff before you accept it.
3. **Run the tests after every change.** Never edit an existing test to make it pass.
4. **Keep command approvals on.** Do not let an agent run a command you have not read.
5. **Start fresh when it drifts.** A new chat with better context beats patching a confused one.

## After the workshop

The [practice repository](https://github.com/datatweets/mobilitypay-api) also works as a **starter kit**. Its rules files (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`), 12 slash-command skills, spec templates, pull-request template and quality gate (`npm run gate`) can be copied into your own projects. Start with the working agreement and Playbook 1 in the **[Playbooks](materials/04_Playbooks.pdf)**.

## A note on versions

The screenshots and instructions were verified with **Cursor 3.29** and **Claude Code 2.1** on macOS in November 2026. AI tools change quickly, so menu names, shortcuts and default modes may differ in your version. When the screen does not match, follow the intent of the step and ask your facilitator.
