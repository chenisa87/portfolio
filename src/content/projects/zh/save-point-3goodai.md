---
title: 存檔點
summary: 參加 2026 三好AI創新應用競賽（大專組 A 類），把大學期末週做成像素 RPG 動畫短片：主角接下一個個幫人的支線任務，倒下時被幫過的人回來組隊救他。畫面與 8-bit 配樂全部用程式生成。
date: 2026-11-27
tags: [Python, Pillow, numpy, ffmpeg, AI, Claude, 動畫]
category: 2026 三好AI創新應用競賽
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

## 題目

2026 三好AI創新應用競賽（佛光大學主辦），大專組 **A 類：AI 數位內容創作**。主題是用 AI 做出能實踐「三好四給」（做好事、說好話、存好心；給人信心、歡喜、希望、方便）的完整作品。

## 作品

約 3 分 25 秒的像素 RPG 風動畫短片，沒有旁白，只用遊戲對話框和打字音效說故事。

- **開始遊戲**：主角是「大學生 Lv.1」，HP 只剩 40%，主線任務「活過期末週」。選單上的 CONTINUE 是灰的，沒有任何存檔。
- **接支線**：雨天共撐一把傘、公車讓座、借出期末筆記。每按一次 [接受]，就 +EXP、「已存檔」。
- **倒下**：幫的人越來越多，自己的報告一直延後，考前一晚在圖書館 HP 歸零，畫面跳出 GAME OVER。
- **隊伍集結**：被幫過的巡邏伯伯、同學、學妹一個個「加入了隊伍」，主角學會按下 [接受] 別人的幫助，HP 回滿。
- **結尾**：回到選單，CONTINUE 亮起，存檔欄列出三筆存檔，第四格空著留給觀眾。

核心訊息是「接受」的兩層意思：接下幫人的任務，也願意接受別人的幫助。

## 做法

| 部分 | 做法 |
| --- | --- |
| 劇本與分鏡 | 和 Claude 討論，劇情走向、角色、台詞都由我用選擇題逐步決定，寫成 22 鏡的逐鏡腳本 |
| 畫面 | Python（Pillow）逐格繪製像素角色、場景、HUD、任務框與對話框 |
| 配樂與音效 | numpy 合成 8-bit 方波音色（主題曲、「叮」、升級音、打字音、雨聲），全部原創 |
| 輸出 | ffmpeg 每鏡編成一段，再串接成完整影片 |
| 文件 | 作品說明書、3 分鐘作品介紹影片、切結書，依官方範本格式完成 |

沒有使用 AI 生圖或 AI 音樂，角色每一鏡都保持一致，改一句台詞只要重算那一鏡。

## 成果

- 完成正片、3 分鐘作品介紹影片（[觀看](https://youtu.be/BlSi-lY18ak)）與作品說明書，三人組隊完成參賽
