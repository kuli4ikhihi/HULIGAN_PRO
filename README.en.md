# HULIGAN_PRO · A personal multimodal AI system

[Русский](README.md) · **English** · [Development journal](https://t.me/legendlair) · [Project history](docs/history.md)

I’m building Hooligan to make everyday life easier. I want to manage tasks, projects and tools through **one conversation** where I can give instructions, return to earlier decisions and see what needs my attention.

![One chat connects the owner to Hooligan for everyday help, development and the Telegram Workshop.](assets/assistant-en.svg)

> “I didn’t want to become a passenger in my own system.”  
> [From my development journal](https://t.me/legendlair/68)

## “I’m back. Where did we leave off?”

I once stepped away from the project for nearly two months. When I came back, I recognized the buttons but could barely remember how the pieces fit together. That gave me [a practical test](https://t.me/legendlair/225). Can I pick up a project without spending the evening reconstructing its history?

These are examples of the conversations I’m designing for. The linked journal entries show the individual pieces I’ve built along the way.

| What I ask | What helps answer it |
| --- | --- |
| **What needs me right now?** | The [project board and “Needs you” panel](https://t.me/legendlair/166) surface tasks where I need to accept a result, stop work or choose a next step. |
| **Why did we decide that?** | The [Chronicler](https://t.me/legendlair/154) records actions, findings and decisions so I can recover the reasoning across chat sessions. |
| **What happened overnight?** | The [Night Foreman](https://t.me/legendlair/146) compares agent activity against the plan and reports deviations in the morning. |
| **Do we already have a tool for this?** | The [Digital Atlas](https://t.me/legendlair/162) maps internal connections. [Radar](https://t.me/legendlair/152) finds outside tools and [Power Eater](https://t.me/legendlair/122) helps identify the useful parts. |

## From conversation to action

One task can involve text, an image and a video. [Visual Recovery](https://t.me/legendlair/137) tracks where an image came from and whether it fits the task. [Video is still harder for local models](https://t.me/legendlair/252). If a file is missing, I can supply it and resume the task.

I [isolate and review new tools](https://t.me/legendlair/142) to define what each can do and who can enable it. I built the [Court of Truth](https://t.me/legendlair/144) so I could see the evidence behind a proposed action before approving it.

## One night, two jobs

I ran **REFLEX ∞** to improve existing features. While Codex worked on cancelled tasks and crash recovery, the Workshop kept publishing.

| X-RAY analysis | Test run | Workshop |
| --- | --- | --- |
| 859 modules and 2,222 connections | 2,067 tests passed | 3 photos and 3 videos published |

These figures come from [one overnight report](https://t.me/legendlair/257). Some fixes still needed a restart at the time.

### One subsystem · The Workshop and Telegram

The Workshop monitors sources and prepares posts. I can check the queue from my phone and step in when a post stalls.

**[Explore the Workshop and its four bots →](docs/workshop.en.md)** · [Published posts](https://t.me/Legendsforge)

## What I’m testing next

How much daily work can Hooligan handle locally for a week without Codex? Can it spot a failed tool, explain where it stopped and tell me which steps are safe to retry?

[Development journal](https://t.me/legendlair) · [Suggest a use case or ask a question](https://github.com/kuli4ikhihi/HULIGAN_PRO/issues)

This repository is a public overview. I keep the core code, configuration, models and operational logs on my own computer.
