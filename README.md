# Kuankuan and Lili — episode 01 pack

A character bible, bilingual image prompts, and a 30-second no-dialogue storyboard for a two-cat series. Built with a [Grok Bot](https://grok.com) that was asked to design the roles and the first episode, then lock them before any generation.

用 [Grok Bot](https://grok.com) 写定的双猫角色卡、中英双语母图提示词，以及第一集约 30 秒、无对白的分镜。先锁设定，再去生成画面。

## Built with Grok Bot / 哪些部分用了 Grok

Grok Bot wrote the character sheets, the mother-image prompts (Chinese and English), the world-continuity rules, and the five-shot EP01 board. A person still chooses the image model, generates the frames, and decides whether to publish.

Grok Bot 负责写出角色卡、母图提示词（中英）、世界连续性规则和 EP01 的五镜分镜。选模型、出图和是否发布，仍由人来做。

## Why this shape / 为什么是这种结构

The pack is built to cut waste, not to chase a new tool:

- Lock two mother images before any motion.
- Keep EP01 around 30 seconds.
- Allow only one complex action in the episode (shot 4).
- Start at 480p, then spend on a higher-resolution pass if the board works.

先锁母图、把第一集压在 30 秒左右、一集只留一个复杂动作、先用 480p 试，是为了少出废片，不是为了换工具。

## What's in this repo

- `docs/ep01-full-pack.md` — the complete pack in one file.
- `docs/characters.md`, `docs/world.md`, `docs/ep01-storyboard.md` — the same material split up.
- `ENGINEERING.md` — a short review of the pack as a process document.

There is no renderer here. The video engine lives in a separate repository (`wayne-lab-video-engine`).

## Author

WAYNE LAB / [@Wayne_ethhhhh](https://x.com/Wayne_ethhhhh)

MIT License.
