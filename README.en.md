![HULIGAN_PRO · Legend’s Workshop](assets/forge.svg)

[Русский](README.md) · **English**　|　[Development journal](https://t.me/legendlair) · [Published posts](https://t.me/Legendsforge) · [Project history in Russian](docs/history.md)

# HULIGAN_PRO · A local AI workshop

I wanted to check on my home computer from work without leaving Telegram. One bot grew into four, and the question I wanted them to answer stayed simple. **Do I need to step in, or can I finish my coffee?**

I’m building HULIGAN_PRO on my home PC to experiment with local models, develop tools for coding tasks and run a Telegram publishing workflow. This repository is a public overview. The core code, configuration, models and operational logs stay private.

![Posts go from sources through the Workshop and queue to Telegram. Missing clips go through manual upload and review.](assets/flow-en.svg)

## When a channel goes quiet

One day I kept checking my phone. A post appeared, then nothing for hours. It turned out the sources had barely published anything. A failed video download can look exactly the same to a reader. As the operator, I want to tell the difference and pick up a stalled post where it stopped.

| Stage | What happens |
| --- | --- |
| Sources | The Workshop checks for new material. |
| Preparation | When all the assets are available, it can prepare and publish a post automatically. |
| Missing video | The Workshop identifies the missing clip. I can download it myself, attach it to the draft and finish editing. |
| Review and queue | I submit the edited post for review, then return it to the publishing queue. |

[See an example on Telegram ↗](https://t.me/Legendsforge/227)

## Four bots, one workshop

| Telegram bot | Role |
| --- | --- |
| **Хулиган · Hooligan** | The conversational character that started the project. |
| **Пульт Хулигана · Control Panel** | Reports project status and checks the queue from my phone. |
| **Связной · Messenger** | Publishes material to the channel. |
| **Смотрящий · Watchkeeper** | Moderates the chat. |

I can configure which bots work in each channel through the Workshop and Studio settings.

## What I can check from my phone

The Control Panel shows pending steps, project status and a link to the latest publication. It flags missing queue data so I can tell when the information is stale. I can also browse sources, drafts and scheduled posts, or chat with a model running on my PC.

<!-- Current Telegram control panel screenshot goes here. -->

**Still testing** — the “Ask Codex” button connects to my experiments with Codex CLI, MCP and tools. I’m verifying the full path from a Telegram request to scheduling a task and getting confirmation that it ran.

## What I’m working on next

I want to prevent duplicate posts during manual recovery, make stale reports easier to spot and give local models more useful tasks. For coding work, my goal is a clear record of what changed, which checks passed and how to roll back. The [original project notes](docs/history.md) describe the early AutoBuild and Foreman experiments. The interface has since changed.

I share the build process in my [development journal](https://t.me/legendlair). You can [see the published output](https://t.me/Legendsforge) or [open an issue](https://github.com/kuli4ikhihi/HULIGAN_PRO/issues) to discuss an idea.
