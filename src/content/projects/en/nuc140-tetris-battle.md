---
title: Two-Player Link Battle Tetris — NUC140
summary: Final project for my microprocessor lab. Two Nu-LB-NUC140 boards linked over UART with three jumper wires play real-time head-to-head Tetris, with a custom CRC-8 packet format, sequenced and re-sent attacks, board sync every 50 ms, garbage cancelling, link-loss recovery and shared pause.
date: 2026-12-14
tags: [C, 嵌入式, Keil, NUC140, UART]
category: Microprocessors
status: completed
group: coursework
featured: false
draft: false
cover: /projects/nuc140-tetris-battle/cover.webp
images: [/projects/nuc140-tetris-battle/1-boot.webp, /projects/nuc140-tetris-battle/2-mode.webp, /projects/nuc140-tetris-battle/3-pairing.webp, /projects/nuc140-tetris-battle/4-practice.webp, /projects/nuc140-tetris-battle/5-lose.webp, /projects/nuc140-tetris-battle/6-win.webp]
video: https://youtu.be/nf_aZWoCvBs
demo: https://claude.ai/artifact/6fjYe5zC5bhnsq9gAbvYDm
---

## Goal

A two-person final project with 陳柏宇: he wanted to link two boards, I wanted to build Tetris, so we combined them into a real-time online-style battle on a microcontroller that copes with sync, disconnects and line noise. I built the game and the screens; he built the two-board UART link and protocol.

## Hardware and peripherals

- **Nu-LB-NUC140 × 2** (Keil, C), both flashed with the same firmware
- UART1 cross-wired with three jumpers (TX↔RX, GND), 115200 8N1
- All drivers written directly against registers, without the course library

| Peripheral | Use |
| --- | --- |
| 128×64 LCD (SPI3) | My board, stats in the middle, opponent's live board top-right |
| 3×3 keypad | Rotate, move, soft drop, hard drop, pause |
| UART1 (interrupts) | Real-time link between boards |
| SysTick (1 ms) | Timing, keypad scan and debounce, 7-segment multiplexing |
| 7-segment display | Lines left / survival time / time left |
| 4 LEDs | Pending garbage, hit flash, danger warning, victory chaser |
| Buzzer | Line clear, TETRIS, hit, countdown, win/lose sounds |

## How it plays

- The first player to press 5 becomes P1 and picks the mode; P2's screen mirrors the choice
- Four modes: **40 LINES**, **SURVIVAL**, **TIME ATK** (1–5 min) and **PRACTICE** (single board, no cable)
- 10×20 board, 7-bag randomizer with identical piece order on both sides; speeds up every 30 s, simple wall kick, ghost piece

## Hard part 1: real-time sync between two boards

- Custom packet `0xAA | type | length | data | CRC-8`; a bad CRC is dropped and the receiver re-syncs on 0xAA
- Attacks carry sequence numbers and are acknowledged; unacknowledged ones are re-sent every 120 ms, so none are lost or applied twice
- Boards sync every 50 ms, so you see the opponent's falling piece top-right
- Interrupt-driven UART with ring buffers keeps the game from stalling
- Test: with 1% of bytes corrupted (about 46% of packets damaged), results and attacks stayed correct

## Hard part 2: attacks and cancelling

- Each row is one 16-bit integer (full row = `0x3FF`), so full-row checks, line clears and garbage pushes are bit operations
- Clearing 2/3/4 lines sends 1/2/4 garbage lines
- Incoming garbage is queued; clearing lines before your next piece locks cancels it, otherwise it rises from the bottom

```c
atk = ATTACK_TABLE[r.cleared];  // {0,0,1,2,4}
while (atk > 0 && t->pend_n > 0) {
    use = min(atk, t->pend_lines[0]);
    t->pend_lines[0] -= use;
    atk -= use;
}
r.attack = atk;                 // the rest is sent
```

## Other details

- SINGLE / DOUBLE / TRIPLE / TETRIS! pop-ups and COMBO counter
- LINK LOST on disconnect with automatic resume; pausing on either side pauses both
- Two-page results: score, lines, time, attack lines, max combo, TETRIS count, PPS
- Hold 9 at boot for a hardware test screen

## Process

- Game logic kept separate from hardware and tested first in a PC simulator that plays two boards against each other
- 24 rule tests plus 14 battle scenarios (noise, unplugging, pause, simultaneous keys, rematch): 93 checks, all passing
- About 17 KB flash and 3.5 KB RAM (the NUC140 has 128 KB / 16 KB)
