---
title: 雙人連線對戰俄羅斯方塊 — NUC140
summary: 微處理機實習期末專題。兩塊 Nu-LB-NUC140 用 3 條杜邦線以 UART 連線，做出即時雙人對戰的俄羅斯方塊：自訂封包加 CRC-8、攻擊序號與重送、盤面每 50ms 同步，並支援攻擊抵銷、斷線恢復與暫停同步。
date: 2026-12-14
tags: [C, 嵌入式, Keil, NUC140, UART]
category: 微處理機
status: completed
group: coursework
featured: false
draft: false
cover: /projects/nuc140-tetris-battle/cover.webp
images: [/projects/nuc140-tetris-battle/1-boot.webp, /projects/nuc140-tetris-battle/2-mode.webp, /projects/nuc140-tetris-battle/3-pairing.webp, /projects/nuc140-tetris-battle/4-practice.webp, /projects/nuc140-tetris-battle/5-lose.webp, /projects/nuc140-tetris-battle/6-win.webp]
video: https://youtu.be/nf_aZWoCvBs
demo: https://claude.ai/artifact/6fjYe5zC5bhnsq9gAbvYDm
---

## 專案目標

和陳柏宇兩人一組的期末專題：他想做兩塊板子連線，我想做俄羅斯方塊，於是合在一起——在單晶片上做出像網路遊戲一樣的即時對戰，同時處理同步、斷線和雜訊。我負責遊戲本體與畫面設計，柏宇負責雙機 UART 連線與通訊協定。

## 硬體與周邊

- **Nu-LB-NUC140 × 2**（Keil、C 語言），兩塊燒同一份程式
- UART1 用 3 條杜邦線交叉連接（TX↔RX、GND），115200 8N1
- 不用課堂函式庫，直接操作暫存器寫所有驅動

| 周邊 | 用途 |
| --- | --- |
| LCD 128×64（SPI3） | 自己的盤面、中間資訊、右上角對手即時盤面 |
| 3×3 鍵盤 | 旋轉、移動、加速、直接落底、暫停 |
| UART1（中斷） | 兩塊板子即時連線 |
| SysTick（1ms） | 計時、鍵盤掃描與去彈跳、七段顯示器多工 |
| 七段顯示器 | 剩餘行數／存活時間／剩餘時間 |
| LED × 4 | 待收垃圾行數、被攻擊閃爍、危險警告、勝利跑馬燈 |
| 蜂鳴器 | 消行、TETRIS、被攻擊、倒數、勝負音效 |

## 玩法

- 開機後先按 5 的人成為 P1 選模式，P2 畫面同步顯示 P1 的選擇
- 四種模式：**40 LINES**（先消滿 40 行贏）、**SURVIVAL**（先疊到頂輸）、**TIME ATK**（1～5 分鐘比分數）、**PRACTICE**（單人練習，不用接線）
- 10×20 盤面、7-bag 出塊，兩邊方塊順序完全相同；每 30 秒加速、簡化版 wall kick、落點預覽

## 難點一：兩塊板子即時同步

- 自訂封包：`0xAA｜類型｜長度｜資料｜CRC-8`，CRC 對不上就丟掉並重新找 0xAA 同步
- 攻擊帶序號，對方回報收到第幾號；沒被確認的攻擊每 120ms 重送，不遺失也不重複
- 盤面每 50ms 同步一次，右上角看得到對手正在掉的方塊
- UART 收送都用中斷＋環形緩衝區，傳資料時遊戲不卡
- 測試：模擬 1% 位元組被改壞（約 46% 封包損壞），勝負與攻擊結果仍然正確

## 難點二：攻擊與抵銷

- 盤面每一列用一個 16-bit 整數表示，滿列 = `0x3FF`，判斷滿列、消行、推垃圾行都只要位元運算
- 消 2／3／4 行送對手 1／2／4 行垃圾
- 收到的垃圾先排隊；下一塊落地前自己有消行就先抵銷，沒消行才從底部冒上來

```c
atk = ATTACK_TABLE[r.cleared];  // {0,0,1,2,4}
while (atk > 0 && t->pend_n > 0) {
    use = min(atk, t->pend_lines[0]);
    t->pend_lines[0] -= use;
    atk -= use;
}
r.attack = atk;                 // 剩下的送出去
```

## 其他細節

- 消行跳出 SINGLE／DOUBLE／TRIPLE／TETRIS! 特效，連續消行顯示 COMBO
- 斷線顯示 LINK LOST，接回自動繼續；任一邊暫停兩邊一起停
- 結果畫面兩頁統計：分數、行數、時間、攻擊行數、最大連擊、TETRIS 次數、PPS
- 開機按住 9 進入硬體測試畫面

## 開發過程

- 遊戲邏輯和硬體分開寫，先在電腦上做模擬器模擬兩塊板子對戰，燒錄前先測過規則和連線
- 24 項規則測試 + 14 個對戰情境（雜訊、拔線、暫停、同時按鍵、再來一局）共 93 項檢查全部通過
- 程式約 17 KB Flash、3.5 KB RAM（NUC140 有 128 KB／16 KB）
