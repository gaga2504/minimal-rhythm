# MINIMAL RHYTHM

極簡風格的網頁音樂遊戲，單一 `index.html`，不需安裝、不需建置，開啟即可遊玩。

## 功能

- 4K（D F J K）／7K（S D F Space J K L）
- 難度 EZ / NM / HD / IN / EX
- 判定：Perfect 100%、Great 35%、Miss 0%；滿分 1,000,000，連擊不影響分數
- 紅色音符：不要按，按下或按住都會扣分
- 長條音符：頭尾各一次判定，分值為單點的 2 倍
- 載入本機音檔（mp3 / wav / ogg / m4a），自動偵測節拍並生成譜面；也有內建示範曲
- 遊戲中按 ↑↓ 調整流速，可選方塊／圓球皮膚
- 內建譜面編輯器，譜面以純文字檔儲存與讀取

## 操作

| 模式 | 按鍵 |
| --- | --- |
| 4K | D F J K |
| 7K | S D F Space J K L |
| 調整流速 | ↑ / ↓ |
| 返回 | Esc |

手機可直接點軌道。

## 譜面檔格式（.txt）

```
# MINIMAL RHYTHM CHART v1
title=我的譜面
audio=song.mp3
keys=4
bpm=128
offset=0.5

1/1 0 tap
1/2.5 2 tap
2/1 1 hold 2/3
3/1 3 red
```

- 每行：`小節/拍 軌道(從 0 起) 類型 [長條結束 小節/拍]`
- 小節與拍從 1 起算，4/4 拍；拍可用小數
- 類型：`tap`、`hold`、`red`
- `offset` 是第 1 小節第 1 拍所在的秒數
- `#` 之後為註解
- 譜面檔不含音檔，重新開啟時請載入同一首歌

## 部署到 GitHub Pages

本專案已附 `.github/workflows/pages.yml`，推送到 `main` 後會自動部署。

1. 建立 repository 並推送本資料夾的所有檔案（含 `.github` 資料夾）
2. 進入 **Settings → Pages**，**Source** 選 `GitHub Actions`
3. 到 **Actions** 分頁確認部署完成，網址為 `https://<你的帳號>.github.io/<repo 名稱>/`

使用 GitHub CLI 的話：

```bash
git init -b main && git add . && git commit -m "init"
gh repo create minimal-rhythm --public --source=. --push
gh api -X POST "repos/{owner}/{repo}/pages" -f build_type=workflow
```

不想用 Actions 也可以：只上傳 `index.html`，Source 選 `Deploy from a branch`（`main` / root）。

## 注意

- 不支援直接貼 YouTube 網址：瀏覽器跨站限制，且轉檔違反 YouTube 條款。請使用自己擁有的音檔。
- 音檔只在本機瀏覽器內解碼，不會上傳。
