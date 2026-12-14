# 金翼球大追逐 / The Giltwing Chase

騎著掃帚追捕金翼球、閃避鐵膽球的魔法飛行遊戲，蝕刻羊皮紙美術風格，繁體中文／English 雙語切換。

A broomstick flying game: chase the Giltwing, dodge the Ironjaws. Etched parchment art, Traditional Chinese / English.

**▶ Play: https://giltwing-chase.pages.dev**

## 玩法 / How to play

- 手指拖曳或 WASD／方向鍵飛行，按住加速鈕（或 Shift）施展俯衝咒衝刺。
- 在時間內抓住金翼球過關；它全力逃竄後會喘氣變慢，那是抓的時機。
- 鐵膽球蓄勢發紅光後會衝撞，被撞暈眩並扣 3 秒。
- Drag or use WASD / arrow keys to fly; hold the boost button (or Shift) for a Dive Charm sprint.
- Catch the Giltwing before time runs out — it tires after a full-speed escape, and that is your moment.
- Ironjaws glow red before charging; a hit stuns you and costs 3 seconds.

## 部署 / Deployment

靜態網站，部署於 Cloudflare Pages（git 連接此 repo，push 到 `main` 自動部署）。
圖片以 base64 文字檔（`*.png.b64`）存放，Pages build 時解碼還原為 PNG：

```sh
for f in *.png.b64; do base64 -d "$f" > "${f%.b64}"; done
```

Static site on Cloudflare Pages, git-connected to this repo (push to `main` to deploy).
Images are stored as base64 text (`*.png.b64`) and decoded back to PNG during the Pages build.

## 授權說明 / Note

本遊戲所有名稱與術語皆為原創（金翼球 Giltwing、鐵膽球 Ironjaw、天環 sky hoops、追金手 Wingcatcher），美術為原創蝕刻風插圖。
All names and terms are original coinages; artwork is original etched-style illustration.
