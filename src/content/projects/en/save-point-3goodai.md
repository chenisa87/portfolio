---
title: Save Point
summary: Entry for the 2026 Three Acts of Goodness AI Innovation Competition (college division, category A) — a pixel-art RPG short film about finals week, where a student takes on side quests to help others and, after a game over, is rescued by the people they helped. All visuals and 8-bit music were generated with code.
date: 2026-11-27
tags: [Python, Pillow, numpy, ffmpeg, AI, Claude, 動畫]
category: 2026 Three Acts of Goodness AI Competition
status: completed
group: competition
cover: /projects/save-point-3goodai/cover.webp
images:
  - /projects/save-point-3goodai/1-quest.webp
  - /projects/save-point-3goodai/2-game-over.webp
  - /projects/save-point-3goodai/3-party.webp
  - /projects/save-point-3goodai/4-save-slots.webp
video: https://youtu.be/4grSOAJF_0o
---

## Brief

The 2026 Three Acts of Goodness AI Innovation Competition (hosted by Fo Guang University), college division **category A: AI digital content**. Entries had to be finished works made with AI that put the "three acts of goodness and four givings" into practice — do good, speak kindly, think well; give confidence, joy, hope and convenience.

## The film

A 3:25 pixel-art RPG short with no narration — the story is told only through game dialogue boxes and typing sounds.

- **New game**: the hero is a "College Student Lv.1" at 40% HP, with the main quest "Survive Finals Week". CONTINUE on the menu is greyed out — no save data.
- **Side quests**: sharing an umbrella in the rain, giving up a bus seat, lending finals notes. Each [Accept] gives +EXP and "Saved".
- **Game over**: helping more and more people, the hero keeps postponing their own report, until HP hits zero in the library the night before the exam.
- **Party up**: the patrol officer, classmate and junior they helped each "joined the party" — the hero learns to [Accept] help in return and HP refills.
- **Ending**: back at the menu, CONTINUE lights up with three save slots filled and a fourth left empty for the viewer.

The core idea is the double meaning of "accept": taking on a quest to help someone, and being willing to accept help yourself.

## How it was made

| Part | Approach |
| --- | --- |
| Script & storyboard | Worked with Claude; I decided the plot, characters and lines step by step through multiple-choice rounds, ending in a 22-shot script |
| Visuals | Python (Pillow) drawing every frame: pixel characters, scenes, HUD, quest boxes, dialogue boxes |
| Music & SFX | 8-bit square-wave synthesis in numpy (theme, chimes, level-up, typing, rain) — all original |
| Output | ffmpeg encodes each shot, then concatenates them into the film |
| Documents | Work description, 3-minute intro video and declaration, following the official templates |

No AI image or music generation was used, so the character stays consistent in every shot, and changing a line only means re-rendering that one shot.

## Outcome

- Delivered the film, a 3-minute intro video ([watch](https://youtu.be/BlSi-lY18ak)) and the written description, and completed the competition as a team of three
